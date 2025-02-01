## Description

**Zefiro** – a fast and resource-efficient engine with native Kubernetes support and a simple, scalable system for creating and running pipelines.

> **Zephyr** (*Italian: **zefiro***) is a word of Greek origin meaning "spring breeze" or "gentle west wind." In Ancient Greek mythology, Zephyr was the god of the west wind, soft and warm.

Pipeline descriptions are based on the [Common Workflow Language](https://www.commonwl.org/) specification, version 1.2 and above.

> [!IMPORTANT]
> This engine is under development. Below describes the common idea of this project. All features mentioned below will be implemented in the future.

## Architecture

![image](https://github.com/user-attachments/assets/4093941b-f1d3-4745-9717-a7e407637d66)

## Features

- Full compatibility with [Kubernetes](https://kubernetes.io/).  
- Support for all cloud storage providers (AWS, Google Cloud, Azure, and others) as well as local storage.
- Ability to run both containerized tools and scripts.  
- A simple and scalable system for linking tools into pipelines.  
- Workflow templates with parameterization via Jinja2.  
- An intuitive and user-friendly graphical interface.  
- Integration with logging and monitoring systems like [OpenSearch](https://opensearch.org) and [Prometheus](https://prometheus.io).  
- A convenient and straightforward API, implemented with [gRPC](https://grpc.io/).  