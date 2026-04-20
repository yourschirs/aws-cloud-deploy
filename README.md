# AWS Cloud Deployment

Migration of a self-hosted Docker stack from a local Proxmox homelab
to AWS EC2, with automated PostgreSQL backups to S3.

## Overview

This project takes the Flask Health Dashboard (Project 2) and deploys
it to a live cloud server accessible from anywhere in the world.

## Architecture
[ Browser / Any Device ]
↓
[ AWS EC2 — t3.micro — EU London ]
↓
[ Nginx :80 ]        ← reverse proxy
↓
[ Flask :5000 ]      ← Python web app
↓
[ PostgreSQL ]       ← metric logging
↓
[ S3 Bucket ]        ← hourly automated backups

## Stack
- AWS EC2 (t3.micro — EU London region)
- AWS S3 (metric log backups)
- AWS IAM (scoped user permissions)
- AWS CLI
- Docker + Docker Compose
- Nginx + Flask + PostgreSQL
- Bash + Cron (automated backup script)

## What I Did

### 1. Launched EC2 Instance
- Ubuntu Server 22.04 LTS on t3.micro (Free Tier)
- Configured security groups for SSH and HTTP access
- Set up SSH key-pair authentication

### 2. Deployed Docker Stack
- Installed Docker and Docker Compose on EC2
- Cloned the flask-dashboard repo from GitHub
- Ran the full multi-container stack with docker-compose up

### 3. Configured IAM & S3
- Created an IAM user with scoped AmazonS3FullAccess policy
- Created an S3 bucket in EU London region
- Configured AWS CLI with IAM credentials on the EC2 instance

### 4. Automated Backups
- Wrote a Bash script to dump PostgreSQL metrics table
- Uploads backup file to S3 with a timestamped filename
- Scheduled via cron to run every hour automatically

## Backup Script

```bash
#!/bin/bash
TIMESTAMP=$(date '+%Y-%m-%d_%H-%M-%S')
BACKUP_FILE="/tmp/metrics_backup_$TIMESTAMP.sql"
S3_BUCKET="s3://your-bucket-name"

docker exec postgres-db pg_dump -U christie -d metricsdb -t metrics > "$BACKUP_FILE"
aws s3 cp "$BACKUP_FILE" "$S3_BUCKET/backups/metrics_backup_$TIMESTAMP.sql"
rm "$BACKUP_FILE"
```

## How to Deploy

```bash
# Clone the dashboard repo
git clone https://github.com/yourusername/flask-dashboard.git
cd flask-dashboard

# Start the stack
docker-compose up -d

# Verify all containers running
docker ps
```

## What I Learned
- Launching and configuring AWS EC2 instances from scratch
- Setting up IAM users with least-privilege permissions
- Deploying Docker Compose stacks to cloud infrastructure
- Writing automated backup scripts with AWS CLI
- The difference between local and cloud networking

## Part of
[Homelab DevOps Portfolio](https://github.com/yourschirs) —
a hands-on Cloud/DevOps learning project built on Proxmox.
