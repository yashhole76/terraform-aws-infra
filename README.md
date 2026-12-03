# terraform-aws-infra
Hands-on AWS Infrastructure as Code (IaC) with Terraform — covering core resources (EC2, S3, DynamoDB), reusable multi-environment modules, EKS clusters, and modern Terraform 1.14+ features (test, check, import, moved).
________________________________________________________________________________________________________________________________________________________________________________________________________________________
# AWS Infrastructure Automation with Terraform

Infrastructure as Code project that provisions a web server and its supporting services on AWS using Terraform. One `terraform apply` creates an nginx web server on EC2, a secured S3 bucket and a DynamoDB table. One `terraform destroy` removes all of it.

![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.5-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-us--west--2-FF9900?logo=amazonaws&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)

## Overview

- Provisions a complete, repeatable AWS environment from code
- Launches an Ubuntu 24.04 EC2 instance and installs nginx automatically at boot (`user_data`)
- Creates an S3 bucket with versioning, encryption and public access blocked
- Creates a DynamoDB table in on-demand mode
- Uses variables with validation, so the environment name and instance type can't be set to invalid values
- Exposes the useful values (public IP, ARN, bucket and table names) as outputs

## Architecture

```
                    Internet
                       │
              HTTP :80 │ SSH :22
                       ▼
        ┌─────────────────────────────┐
        │   Security Group            │
        │   (default VPC)             │
        │   ┌───────────────────────┐ │
        │   │  EC2  (Ubuntu 24.04)  │ │
        │   │  nginx via user_data  │ │
        │   └───────────────────────┘ │
        └─────────────────────────────┘

        ┌──────────────────┐   ┌──────────────────┐
        │  S3 bucket       │   │  DynamoDB table  │
        │  • versioning    │   │  • on-demand     │
        │  • AES-256       │   │  • hash key: id  │
        │  • public blocked│   │                  │
        └──────────────────┘   └──────────────────┘
```

## Resources created

| Service | Resource |
|---------|----------|
| EC2 | Instance (`t3.micro`), key pair, latest Ubuntu 24.04 AMI via data source |
| VPC | Default VPC, security group, ingress rules for SSH (22) and HTTP (80), egress rule for all traffic |
| S3 | Bucket, versioning, server-side encryption (AES-256), public access block |
| DynamoDB | Table with `PAY_PER_REQUEST` billing |

Total: 12 resources.

## How it works

1. `terraform init` downloads the AWS provider. `terraform.tf` pins the Terraform and provider versions and sets the region.
2. `variables.tf` defines the inputs (environment, instance type, region, SSH CIDR). Validation rules reject invalid values before anything is created.
3. `terraform plan` compares the code with what exists in AWS and shows exactly what will change.
4. `terraform apply` creates the resources in dependency order. The key pair and security group are created before the EC2 instance, and the S3 settings wait for the bucket. Independent resources are created in parallel.
5. The EC2 instance launches from the latest Ubuntu 24.04 AMI, found with a data source instead of a hardcoded ID. A `user_data` script installs and starts nginx on first boot.
6. A security group allows HTTP from anywhere and SSH from a CIDR block you choose.
7. Terraform prints the outputs: public IP, instance ARN, bucket name and table name.

## Tech stack

Terraform · AWS (EC2, VPC, S3, DynamoDB) · Ubuntu 24.04 · nginx · Bash

## Project structure

```
.
├── terraform.tf     # Terraform and provider version constraints, AWS provider
├── variables.tf     # Input variables with validation
├── ec2.tf           # AMI lookup, key pair, security group, EC2 instance
├── s3.tf            # S3 bucket and its security settings
├── dynamodb.tf      # DynamoDB table
├── outputs.tf       # Output values
├── script.sh        # user_data script: installs and starts nginx
└── terra-key.pub    # SSH public key (private key is not stored in the repo)
```

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) 1.5 or later
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html) configured with credentials (`aws configure`)
- An AWS account with permissions for EC2, S3 and DynamoDB

## Deployment

**1. Clone the repository**
```sh
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

**2. Generate an SSH key pair**
```sh
ssh-keygen -t ed25519 -f terra-key
```

**3. Set a globally unique S3 bucket name** in `s3.tf` (S3 bucket names are unique across all AWS accounts).

**4. Deploy**
```sh
terraform init
terraform validate
terraform plan
terraform apply
```

To restrict SSH access to your own IP:
```sh
terraform apply -var="ssh_cidr=<your-public-ip>/32"
```

## Verify the deployment

```sh
terraform output
```

- Open `http://<ec2_public_ip>` in a browser to see the nginx page served by the instance
- Connect over SSH: `ssh -i terra-key ubuntu@<ec2_public_ip>`

## Clean up

```sh
terraform destroy
```

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `aws_region` | AWS region to deploy into | `us-west-2` |
| `instance_type` | EC2 instance type (`t2`/`t3` micro, small, medium) | `t3.micro` |
| `my_environment` | Environment name: `dev`, `staging` or `prd` (used in names and tags) | `dev` |
| `ssh_cidr` | CIDR block allowed to connect over SSH | `0.0.0.0/0` |

## Outputs

| Output | Description |
|--------|-------------|
| `ec2_arn` | ARN of the EC2 instance |
| `ec2_public_ip` | Public IP of the web server |
| `s3_bucket_name` | Name of the S3 bucket |
| `dynamodb_table_name` | Name of the DynamoDB table |

## Screenshots

**Terraform apply**

![apply](screenshots/01-apply-complete.png)

**Managed resources**

![state](screenshots/02-state-list.png)

**EC2 instance**

![ec2](screenshots/03-ec2.png)

**Security group**

![sg](screenshots/04-security-group.png)

**S3 bucket**

![s3](screenshots/05-s3.png)

**DynamoDB table**

![dynamodb](screenshots/06-dynamodb.png)

**Web server response**

![web](screenshots/07-browser.png)

## Security

- S3 bucket has all public access blocked, versioning on and server-side encryption enabled
- SSH access can be limited to a single IP through the `ssh_cidr` variable
- The EC2 instance requires IMDSv2 (`http_tokens = required`)
- Private keys and Terraform state files are excluded from version control via `.gitignore`

## Future improvements

- Store Terraform state remotely in S3 with DynamoDB state locking
- Refactor into reusable modules for multiple environments
- Add a custom VPC with public and private subnets
- Add an Application Load Balancer and Auto Scaling
- Run `terraform fmt` and `validate` in a GitHub Actions pipeline

## Author

**Yash**
[GitHub](https://github.com/<your-username>) · [LinkedIn](https://www.linkedin.com/in/<your-profile>)

## Reference

Built while following [LondheShubham153/terraform-for-devops](https://github.com/LondheShubham153/terraform-for-devops).
