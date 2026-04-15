---
theme: the-unnamed
title: 25 Servicios clave de AWS
lang: es
transition: fade
---
<!-- rumdl-disable-file -->

# 25 Servicios clave de AWS

... de más de 200 que actualmente existen en el catálogo de AWS

---
layout: about-me
transition: fade-out

helloMsg: $ whoami
name: Tony Palma
imageSrc: https://avatars.githubusercontent.com/u/22406372?v=4
position: left
job: Lead Security Systems Engineer
social1: "@xbytemx"
social2: xbyte.mx
social3: xbytemx@pm.me
---

---

# Agenda

1. Porque solo 25?
2. Servicios de AWS por categorías
3. Compute
4. Storage
5. Databases
6. Analytics
7. Application integration

---

# Agenda

8. Cloud Financial Management
9. Containers
10. Machine Learning (ML) and Artificial Intelligence (AI)
11. Management and governance
12. Migration and transfer
13. Networking and content delivery
14. Security, identity, and compliance

---
layout: section
transition: slide-left
---

# Porque solo 25 servicios?

---
layout: default
---

# Por hoy solo 25

- Hay servicios que no conozco de primera mano
- No me ha tocado ver ninguna compañía usando los 200 servicios, pero sí estos 25
- Algunos de los servicios restantes son de nicho; es importante saber de su existencia
- Hablar en detalle requiere más tiempo
- Entender y hablar en términos de arquitecturas para la nube nativa
- Muchos de estos 25 servicios son la base para otros servicios, a veces incluidos en un solo checkbox
- Comprender las capas de servicios a partir de una base inicial
- En realidad mi primer numero fue 52 servicios

---
layout: section
transition: slide-left
---

# Servicios de AWS por categorias

---
layout: default
---

# Powered by AWS Whitepapers

[https://docs.aws.amazon.com/whitepapers/latest/aws-overview/amazon-web-services-cloud-platform.html](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/amazon-web-services-cloud-platform.html)

<Transform :scale="0.8" origin="top center">

![whitepaper](./assets/whitepaper.png)

</Transform>

---
transition: fade-out
zoom: 0.45
---

| Category Icon | Category Name | Total Services |
| --- | --- | --- |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/analytics-icon.jpg) | AWS Analytics | 22 -> 2 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/application-integration-icon.jpg) | AWS application integration | 9 -> 2 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/blockchain-icon.jpg) | AWS Blockchain | 1 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/business-applications-icon.jpg) | AWS Business Applications | 8 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/cost-management-icon.jpg) | AWS Cloud Financial Management | 6 -> 1 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/compute-icon.jpg) | AWS Compute Services | 15 -> 2 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/customer-enablement-icon.png) | Customer Enablement | 2 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/containers-icon.jpg) | AWS Containers | 5 -> 2 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/database-icon.jpg) | AWS Database | 13 -> 3  |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/dev-tools-icon.jpg) | AWS Developer Tools | 13 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/end-user-computing-icon.jpg) | AWS End User Computing | 5 |

<!-- Aqui hay 12 -->

---
transition: fade-out
zoom: 0.45
---

| Category Icon | Category Name | Total Services |
| --- | --- | --- |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/front-end-web-and-mobile-icon.jpg) | AWS Front-end web and mobile | 5 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/game-tech-icon.jpg) | AWS Game Tech | 1 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/iot-icon.jpg) | AWS Internet of Things (IoT) | 13 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/ml-icon.jpg) | AWS Machine Learning (ML) and Artificial Intelligence (AI) | 28 -> 2 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/management-governance-icon.jpg) | AWS Management and Governance | 22 -> 3 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/media-services-icon.jpg) | AWS Media | 10 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/migration-transfer-icon.jpg) | AWS Migration and Transfer | 8 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/networking-content-delivery-icon.jpg) | AWS Networking and Content Delivery | 16 -> 4 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/quantum-technologies-icon.jpg) | AWS Quantum Technologies | 1 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/satellite-icon.jpg) | AWS Satellite | 1 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/security-id-compliance-icon.jpg) | AWS Security, Identity, and Compliance | 23 -> 4 |
| ![](https://docs.aws.amazon.com/images/whitepapers/latest/aws-overview/images/storage-icon.jpg) | AWS Storage | 11 -> 3 |

<!-- Aqui hay 13 -->

---
layout: section
transition: slide-left
---

# Compute

---

# Compute -> Elastic Compute Cloud (EC2)

Amazon Elastic Compute Cloud (Amazon EC2) is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale computing easier for developers.

The simple web interface of Amazon EC2 allows you to obtain and configure capacity with minimal friction. It provides you with complete control of your computing resources and lets you run on Amazon’s proven computing environment. Amazon EC2 reduces the time required to obtain and boot new server instances (called Amazon EC2 instances) to minutes, allowing you to quickly scale capacity, both up and down, as your computing requirements change. Amazon EC2 changes the economics of computing by allowing you to pay only for capacity that you actually use. Amazon EC2 provides developers and system administrators the tools to build failure resilient applications and isolate themselves from common failure scenarios.

[https://aws.amazon.com/ec2/getting-started/](https://aws.amazon.com/ec2/getting-started/)

---

# Compute -> Lambda

AWS Lambda lets you run code without provisioning or managing servers. You pay only for the compute time you consume—there is no charge when your code is not running. With Lambda, you can run code for virtually any type of application or backend service—all with zero administration. Just upload your code, and Lambda takes care of everything required to run and scale your code with high availability. You can set up your code to automatically run from other AWS services, or you can call it directly from any web or mobile app. 

[https://aws.amazon.com/lambda/getting-started/](https://aws.amazon.com/lambda/getting-started/)

---
layout: section
transition: slide-left
---

# Storage

---

# Storage -> Simple Storage Service (S3)

Amazon Simple Storage Service (Amazon S3) is an object storage service that offers industry-leading scalability, data availability, security, and performance. This means customers of all sizes and industries can use it to store and protect any amount of data for a range of use cases, such as websites, mobile applications, backup and restore, archive, enterprise applications, IoT devices, and big data analytics. Amazon S3 provides easy-to-use management features so you can organize your data and configure finely-tuned access controls to meet your specific business, organizational, and compliance requirements. Amazon S3 is designed for 99.999999999% (11 9s) of durability, and stores data for millions of applications for companies all around the world.

[https://aws.amazon.com/s3/getting-started/](https://aws.amazon.com/s3/getting-started/)

---

# Storage -> Elastic Block Store (EBS)

Amazon Elastic Block Store (Amazon EBS) provides persistent block storage volumes for use with Amazon EC2 instances in the AWS Cloud. Each Amazon EBS volume is automatically replicated within its Availability Zone to protect you from component failure, offering high availability and durability. Amazon EBS volumes offer the consistent and low-latency performance needed to run your workloads. With Amazon EBS, you can scale your usage up or down within minutes—all while paying a low price for only what you provision.

[https://aws.amazon.com/ebs/getting-started/](https://aws.amazon.com/ebs/getting-started/)

---

# Storage -> Elastic File System (EFS)

Amazon Elastic File System (Amazon EFS) provides a simple, scalable, elastic file system for Linux-based workloads for use with AWS Cloud services and on-premises resources. It is built to scale on demand to petabytes without disrupting applications, growing and shrinking automatically as you add and remove files, so your applications have the storage they need – when they need it. It is designed to provide massively parallel shared access to thousands of Amazon EC2 instances, enabling your applications to achieve high levels of aggregate throughput and IOPS with consistent low latencies. Amazon EFS is a fully managed service that requires no changes to your existing applications and tools, providing access through a standard file system interface for seamless integration. Amazon EFS is a regional service storing data within and across multiple Availability Zones (AZs) for high availability and durability. You can access your file systems across Availability Zones and AWS Regions and share files between thousands of Amazon EC2 instances and on-premises servers via Direct Connect or Site-to-Site VPN.

[https://aws.amazon.com/efs/getting-started/](https://aws.amazon.com/efs/getting-started/)

---
layout: section
transition: slide-left
---

# Databases

---

# Databases -> Relational Database Service (RDS)

Amazon Relational Database Service (Amazon RDS) makes it easy to set up, operate, and scale a relational database in the cloud. It provides cost-efficient and resizable capacity while automating time-consuming administration tasks such as hardware provisioning, database setup, patching and backups. It frees you to focus on your applications so you can give them the fast performance, high availability, security and compatibility they need.

Amazon RDS is available on several database instance types—optimized for memory, performance or I/O—and provides you with six familiar database engines to choose from, including MySQL, MariaDB, PostgreSQL, Oracle Database, Microsoft SQL Server, and Amazon RDS on AWS Outposts. You can use the AWS Database Migration Service to easily migrate or replicate your existing databases to Amazon RDS.

[https://aws.amazon.com/rds/resources/](https://aws.amazon.com/rds/resources/)

---

# Databases -> Aurora

Amazon Aurora is a MySQL and PostgreSQL compatible relational database engine that combines the speed and availability of high-end commercial databases with the simplicity and cost-effectiveness of open source databases.

Amazon Aurora is up to five times faster than standard MySQL databases and three times faster than standard PostgreSQL databases. It provides the security, availability, and reliability of commercial databases at 1/10th the cost. Amazon Aurora is fully managed by Amazon Relational Database Service (Amazon RDS), which automates time-consuming administration tasks such as hardware provisioning, database setup, patching, and backups.

Amazon Aurora features a distributed, fault-tolerant, self-healing storage system that auto-scales up to 128TB per database instance. It delivers high performance and availability with up to 15 low-latency read replicas, point-in-time recovery, continuous backup to Amazon S3, and replication across three Availability Zones (AZs).

[https://aws.amazon.com/rds/aurora/resources/](https://aws.amazon.com/rds/aurora/resources/)

---

# Databases -> DynamoDB

Amazon DynamoDB is a key-value and document database that delivers single-digit millisecond performance at any scale. It's a fully managed, multi-Region database with built-in security, backup and restore, and in-memory caching for internet-scale applications. DynamoDB can handle more than 10 trillion requests per day and support peaks of more than 20 million requests per second.

Many of the world's fastest growing businesses such as Lyft, Airbnb, and Redfin, as well as enterprises such as Samsung, Toyota, and Capital One, depend on the scale and performance of DynamoDB to support their mission-critical workloads.

Hundreds of thousands of AWS customers have chosen DynamoDB as their key-value and document database for mobile, web, gaming, ad tech, Internet of Things (IoT), and other applications that need low-latency data access at any scale. Create a new table for your application and let DynamoDB handle the rest.

[https://aws.amazon.com/dynamodb/resources/](https://aws.amazon.com/dynamodb/resources/)

---
layout: section
transition: slide-left
---

# Analytics

---

# Analytics -> Athena

Amazon Athena is an interactive query service that makes it easy to analyze data in Amazon S3 using standard SQL. Athena is serverless, so there is no infrastructure to manage, and you pay only for the queries that you run.

Athena is easy to use. Simply point to your data in Amazon S3, deﬁne the schema, and start querying using standard SQL. Most results are delivered within seconds. With Athena, there’s no need for complex extract, transform, and load (ETL) jobs to prepare your data for analysis. This makes it easy for anyone with SQL skills to quickly analyze large-scale datasets.

Athena is out-of-the-box integrated with AWS Glue Data Catalog, allowing you to create a unified metadata repository across various services, crawl data sources to discover schemas and populate your Catalog with new and modified table and partition definitions, and maintain schema versioning.

[https://aws.amazon.com/athena/getting-started/](https://aws.amazon.com/athena/getting-started/)

---

# Analytics -> OpenSearch

Amazon OpenSearch Service (OpenSearch Service) makes it easy to deploy, secure, operate, and scale OpenSearch to search, analyze, and visualize data in real-time. With Amazon OpenSearch Service, you get easy-to-use APIs and real-time analytics capabilities to power use-cases such as log analytics, full-text search, application monitoring, and clickstream analytics, with enterprise-grade availability, scalability, and security. The service offers integrations with open-source tools such as OpenSearch Dashboards and Logstash for data ingestion and visualization. It also integrates seamlessly with other AWS services such as Amazon Virtual Private Cloud (Amazon VPC), AWS Key Management Service (AWS KMS), Amazon Data Firehose, AWS Lambda, AWS Identity and Access Management (IAM), Amazon Cognito, and Amazon CloudWatch, so that you can go from raw data to actionable insights quickly. 

[https://aws.amazon.com/opensearch-service/getting-started/](https://aws.amazon.com/opensearch-service/getting-started/)

---
layout: section
transition: slide-left
---

# Application integration

---

# Application integration -> Simple Notification Service (SNS)

Amazon Simple Notification Service (Amazon SNS) is a highly available, durable, secure, fully managed pub/sub messaging service that enables you to decouple microservices, distributed systems, and serverless applications. Amazon SNS provides topics for high-throughput, push-based, many-to-many messaging. Using Amazon SNS topics, your publisher systems can fan out messages to a large number of subscriber endpoints for parallel processing, including Amazon SQS queues, AWS Lambda functions, and HTTP/S webhooks. Additionally, SNS can be used to fan out notifications to end users using mobile push, SMS, and email.

[https://aws.amazon.com/sns/getting-started/](https://aws.amazon.com/sns/getting-started/)

---

# Application integration -> Amazon Simple Queue Service (SQS)

Amazon Simple Queue Service (Amazon SQS) is a fully managed message queuing service that enables you to decouple and scale microservices, distributed systems, and serverless applications. SQS eliminates the complexity and overhead associated with managing and operating message oriented middleware, and empowers developers to focus on differentiating work. Using Amazon SQS, you can send, store, and receive messages between software components at any volume, without losing messages or requiring other services to be available. Get started with Amazon SQS in minutes using the AWS Management Console, AWS CLI, or SDK of your choice, and three simple commands.

Amazon SQS offers two types of message queues. Standard queues offer maximum throughput, best-effort ordering, and at-least-once delivery. Amazon SQS FIFO queues are designed to guarantee that messages are processed exactly once, in the exact order that they are sent.

[https://aws.amazon.com/sqs/getting-started/](https://aws.amazon.com/sqs/getting-started/)

---
layout: section
transition: slide-left
---

# Cloud Financial Management

---

# Cloud Financial Management -> Cost Explorer

AWS Cost Explorer has an easy-to-use interface that lets you visualize, understand, and manage your AWS costs and usage over time. Get started quickly by creating custom reports (including charts and tabular data) that analyze cost and usage data, both at a high level (such as total costs and usage across all accounts) and for highly-specific requests (such as m2.2xlarge costs within account Y that are tagged “project: secretProject”).

[https://aws.amazon.com/aws-cost-management/aws-cost-explorer/getting-started/](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/getting-started/)

---
layout: section
transition: slide-left
---

# Containers

---

# Containers -> Elastic Container Service (ECS)

Amazon Elastic Container Service (Amazon ECS) is a highly scalable, high-performance container orchestration service that supports Docker containers and allows you to easily run and scale containerized applications on AWS. Amazon ECS eliminates the need for you to install and operate your own container orchestration software, manage and scale a cluster of virtual machines (VMs), or schedule containers on those VMs.

With simple API calls, you can launch and stop Docker-enabled applications, query the complete state of your application, and access many familiar features such as IAM roles, security groups, load balancers, Amazon CloudWatch Events, CloudFormation templates, and AWS CloudTrail logs.

[https://aws.amazon.com/ecs/getting-started/](https://aws.amazon.com/ecs/getting-started/)

---

# Containers -> Elastic Kubernetes Service (EKS)

Amazon Elastic Kubernetes Service (Amazon EKS) makes it easy to deploy, manage, and scale containerized applications using Kubernetes on AWS.

Amazon EKS runs the Kubernetes management infrastructure for you across multiple AWS Availability Zones to eliminate a single point of failure. Amazon EKS is certified Kubernetes conformant so you can use existing tooling and plugins from partners and the Kubernetes community. Applications running on any standard Kubernetes environment are fully compatible and can be easily migrated to Amazon EKS.

[https://aws.amazon.com/eks/getting-started/](https://aws.amazon.com/eks/getting-started/)

---
layout: section
transition: slide-left
---

# Machine Learning (ML) and Artificial Intelligence (AI)

---

# Machine Learning (ML) and Artificial Intelligence (AI) -> Bedrock

Amazon Bedrock is a fully managed service that makes foundational models (FMs) from Amazon and leading AI companies available through an API. With the Amazon Bedrock serverless experience, you can quickly get started, experiment with FMs, privately customize them with your own data, and seamlessly integrate and deploy FMs into your AWS applications.

You can choose from a variety of foundation models from leading AI companies, such as AI21 Labs, Anthropic, Cohere, DeepSeek, Luma, Meta, Mistral AI, and Stability AI. Or you can use the Amazon Nova foundation models available exclusively in Amazon Bedrock.

[https://aws.amazon.com/bedrock/getting-started/](https://aws.amazon.com/bedrock/getting-started/)

---

# Machine Learning (ML) and Artificial Intelligence (AI) -> SagerMaker

With Amazon SageMaker AI, you can build, train, and deploy ML models for any use case with fully managed infrastructure, tools, and workflows. SageMaker AI removes the heavy lifting from each step of the ML process to make it easier to develop high-quality models. SageMaker AI provides all of the components used for ML in a single toolset so models get to production faster with much less effort and at lower cost.

[https://aws.amazon.com/sagemaker/ai/](https://aws.amazon.com/sagemaker/ai/)

---
layout: section
transition: slide-left
---

# Management and governance

---

# Management and governance -> CloudTrail

AWS CloudTrail is a web service that records AWS API calls for your account and delivers log files to you. The recorded information includes the identity of the API caller, the time of the API call, the source IP address of the API caller, the request parameters, and the response elements returned by the AWS service.

With CloudTrail, you can get a history of AWS API calls for your account, including API calls made using the AWS Management Console, AWS SDKs, command line tools, and higher-level AWS services (such as CloudFormation). The AWS API call history produced by CloudTrail enables security analysis, resource change tracking, and compliance auditing.

[https://aws.amazon.com/cloudtrail/getting-started/](https://aws.amazon.com/cloudtrail/getting-started/)

---

# Management and governance -> CloudWatch

Amazon CloudWatch is a monitoring and management service built for developers, system operators, site reliability engineers (SRE), and IT managers. CloudWatch provides you with data and actionable insights to monitor your applications, understand and respond to system-wide performance changes, optimize resource utilization, and get a unified view of operational health. CloudWatch collects monitoring and operational data in the form of logs, metrics, and events, providing you with a unified view of AWS resources, applications and services that run on AWS, and on-premises servers. You can use CloudWatch to set high resolution alarms, visualize logs and metrics side by side, take automated actions, troubleshoot issues, and discover insights to optimize your applications, and ensure they are running smoothly.

[https://aws.amazon.com/cloudwatch/getting-started/](https://aws.amazon.com/cloudwatch/getting-started/)

---

# Management and governance -> Organizations

AWS Organizations helps you centrally manage and govern your environment as you grow and scale your AWS resources. Using AWS Organizations, you can programmatically create new AWS accounts and allocate resources, group accounts to organize your workflows, apply policies to accounts or groups for governance, and simplify billing by using a single payment method for all of your accounts.

In addition, AWS Organizations is integrated with other AWS services so you can define central configurations, security mechanisms, audit requirements, and resource sharing across accounts in your organization. AWS Organizations is available to all AWS customers at no additional charge.

[https://aws.amazon.com/organizations/getting-started/best-practices/](https://aws.amazon.com/organizations/getting-started/best-practices/)

---
layout: section
transition: slide-left
---

# Networking and content delivery

---

# Networking and content delivery -> API Gateway

Amazon API Gateway is a fully managed service that makes it easy for developers to create, publish, maintain, monitor, and secure APIs at any scale. With a few clicks in the AWS Management Console, you can create an API that acts as a “front door” for applications to access data, business logic, or functionality from your back-end services, such as workloads running on Amazon EC2, code running on AWS Lambda, or any web application. Amazon API Gateway handles all the tasks involved in accepting and processing up to hundreds of thousands of concurrent API calls, including traﬃc management, authorization and access control, monitoring, and API version management.

[https://aws.amazon.com/api-gateway/getting-started/](https://aws.amazon.com/api-gateway/getting-started/)

---

# Networking and content delivery -> CloudFront

Amazon CloudFront is a fast content delivery network (CDN) service that securely delivers data, videos, applications, and APIs to customers globally with low latency, high transfer speeds, all within a developer-friendly environment. CloudFront is integrated with AWS – both physical locations that are directly connected to the AWS global infrastructure, as well as other AWS services. CloudFront works seamlessly with services including AWS Shield for DDoS mitigation, Amazon S3, Elastic Load Balancing or Amazon EC2 as origins for your applications, and Lambda@Edge to run custom code closer to customers’ users and to customize the user experience.

You can get started with the content delivery network in minutes, using the same AWS tools that you're already familiar with: APIs, AWS Management Console, CloudFormation, CLIs, and SDKs. Amazon CDN offers a simple, pay-as-you-go pricing model with no upfront fees or required long-term contracts, and support for the CDN is included in your existing Support subscription.

[https://aws.amazon.com/cloudfront/getting-started/](https://aws.amazon.com/cloudfront/getting-started/)

---

# Networking and content delivery -> Elastic Load Balancing (ELB)

Elastic Load Balancing (ELB) automatically distributes incoming application traffic across multiple targets, such as Amazon EC2 instances, containers, and IP addresses. It can handle the varying load of your application traffic in a single Availability Zone or across multiple Availability Zones. Elastic Load Balancing offers four types of load balancers that all feature the high availability, automatic scaling, and robust security necessary to make your applications fault tolerant.

- Application Load Balancer
- Network Load Balancer
- Gateway Load Balancer

[https://aws.amazon.com/elasticloadbalancing/getting-started/](https://aws.amazon.com/elasticloadbalancing/getting-started/)

---

# Networking and content delivery -> Route 53 (R53)

Amazon Route 53 is a highly available and scalable cloud Domain Name System (DNS) web service. It is designed to give developers and businesses an extremely reliable and cost-effective way to route users to internet applications by translating human-readable names, such as www.example.com, into the numeric IP addresses, such as 192.0.2.1, that computers use to connect to each other. Amazon Route 53 is fully compliant with IPv6 as well.

Amazon Route 53 traffic flow makes it easy for you to manage traffic globally through a variety of routing types, including latency-based routing, Geo DNS, and weighted round robin—all of which can be combined with DNS Failover in order to enable a variety of low-latency, fault-tolerant architectures. Using Amazon Route 53 traffic flow’s simple visual editor, you can easily manage how your end users are routed to your application’s endpoints—whether in a single AWS Region or distributed around the globe. Amazon Route 53 also offers Domain Name Registration—you can purchase and manage domain names such as example.com and Amazon Route 53 will automatically configure DNS settings for your domains.

[https://aws.amazon.com/route53/resources/](https://aws.amazon.com/route53/resources/)

---
layout: section
transition: slide-left
---

# Security, identity, and compliance

---

# Security, identity, and compliance -> GuardDuty

Amazon GuardDuty is a threat detection service that continuously monitors for malicious activity and anomalous behavior to protect your AWS accounts, workloads, Kubernetes clusters, and data stored in Amazon Simple Storage Service (Amazon S3). The GuardDuty service monitors for activity such as unusual API calls, unauthorized deployments, and exfiltrated credentials that indicate a possible account reconnaissance or compromise.

Enabled with a few clicks in the AWS Management Console and easily administrated organization-wide with its support of AWS Organizations, Amazon GuardDuty can immediately begin analyzing billions of events across your AWS accounts for signs of unauthorized use. GuardDuty identifies suspected attackers through integrated threat intelligence feeds and machine learning anomaly detection to detect anomalies in account and workload activity. When potential unauthorized use is detected, the service delivers a detailed finding to the GuardDuty console, Amazon CloudWatch Events, and AWS Security Hub CSPM. This makes findings actionable and easy to integrate into existing event management and workflow systems. Further investigation to determine the root cause of a finding is easily accomplished by using Amazon Detective directly from the GuardDuty console.

[https://aws.amazon.com/guardduty/getting-started/](https://aws.amazon.com/guardduty/getting-started/)

---

# Security, identity, and compliance -> Identity and Access Management (IAM)

AWS Identity and Access Management (IAM) enables you to securely control access to AWS services and resources for your AWS users, groups, and roles. Using IAM, you can create and manage fine-grained access controls with permissions, specify who can access which services and resources, and under which conditions. IAM allows you to do the following:

You manage AWS permissions for your workforce users and workloads in AWS IAM Identity Center (IAM Identity Center).

Manage single-account IAM permissions

Manage single-account IAM roles

[https://aws.amazon.com/iam/getting-started/](https://aws.amazon.com/iam/getting-started/)

---

# Security, identity, and compliance -> Key Management Service (KMS)

AWS Key Management Service (AWS KMS) makes it easy for you to create and manage cryptographic keys and control their use across a wide range of AWS services and in your applications. AWS KMS uses hardware security modules (HSM) to protect and validate your AWS KMS keys under the FIPS 140-2 Cryptographic Module Validation Program. AWS KMS is integrated with AWS CloudTrail to provide you with logs of all key usage to help meet your regulatory and compliance needs.

[https://aws.amazon.com/kms/getting-started/](https://aws.amazon.com/kms/getting-started/)

---

# Security, identity, and compliance -> Secrets Manager

AWS Secrets Manager helps you protect secrets needed to access your applications, services, and IT resources. The service enables you to easily rotate, manage, and retrieve database credentials, API keys, and other secrets throughout their lifecycle. Users and applications retrieve secrets with a call toSecrets Manager APIs, eliminating the need to hardcode sensitive information in plain text. Secrets Manager offers secret rotation with built-in integration for Amazon RDS, Amazon Redshift, and Amazon DocumentDB. The service is also extensible to other types of secrets, including API keys and OAuth tokens. In addition, Secrets Manager enables you to control access to secrets using fine-grained permissions and audit secret rotation centrally for resources in the AWS Cloud, third-party services, and on-premises.

[https://aws.amazon.com/secrets-manager/getting-started/](https://aws.amazon.com/secrets-manager/getting-started/)

---
transition: fade-out
layout: section
---

# Conclusiones

---
layout: center
---

# Gracias \!

Preguntas?

<!-- vim: set fenc=utf-8 spell spl=es_mx: -->
