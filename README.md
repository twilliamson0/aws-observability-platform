# aws-observability-platform
Infra monitoring on AWS. Terraform IaC, Prometheus monitoring, grafana visualization, github actions ci/cd


Design notes:

Architecture
Github actions pipeline deploys Terraform configuration of EC2 instances with prometheus installed. Promethus pulls data which grafana can access.

Network Layout

Decisions
~setup~
Chose to use already existing open source tools to build typical industy experience
Set up an admin user account for the AWS project because I am too broke to get hacked (and security :p)

~building dashboard~
choosing to use the already existing node exporter docker image because its so easy duh