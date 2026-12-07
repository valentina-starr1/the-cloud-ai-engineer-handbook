# Cloud AI Engineering Glossary

A concise reference to concepts used throughout the handbook. Entries are explanatory and do not change any code or deployment behavior.

## Terms

- **Accelerator** — Specialized hardware, such as a GPU, used to speed up compute-intensive workloads.

- **Autoscaling** — Adjusting the number of service replicas or compute nodes in response to observed or forecast demand.
- **Batch inference** — Running predictions over a collection of inputs together, often to improve throughput and resource efficiency.
- **Blue-green deployment** — Maintaining two production environments and shifting traffic to the new one after it is ready.
- **Canary release** — Sending a small share of production traffic to a new version before expanding the rollout.
- **Checkpoint** — A saved snapshot of model or training state that allows work to resume or a model to be restored.
- **Container** — A packaged application and its dependencies that runs with an isolated process environment.
- **Control plane** — The components that manage configuration and lifecycle of a distributed system.
- **Data drift** — A change over time in the input data distribution compared with the data used during model development.
- **Data plane** — The components that handle live requests or data processing in a distributed system.
- **Embedding** — A numeric vector representation that captures useful semantic or structural properties of an item.
- **Endpoint** — A network address through which a service or model accepts requests.
- **Feature store** — A system for defining, managing, and serving features used by machine learning models.
- **Fine-tuning** — Further training a pretrained model on a focused dataset to adapt its behavior to a task or domain.
- **GPU** — A parallel processor commonly used to accelerate neural network training and inference.
- **Horizontal scaling** — Increasing capacity by adding instances or nodes that share the workload.
- **Inference** — Using a trained model to produce outputs from new input data.
- **Inference server** — A service that loads models and exposes prediction requests over a network interface.
- **Ingress** — A rule or controller that routes external network traffic to services inside a cluster.
- **Infrastructure as code** — Managing infrastructure configuration through version-controlled declarative or imperative files.
- **Latency** — The elapsed time between a request being made and its response being available.
- **Load balancer** — A component that distributes requests across multiple service instances.
- **LoRA** — Low-Rank Adaptation, a parameter-efficient fine-tuning method that trains small adapter matrices.
- **Model artifact** — A packaged model file and related metadata required to load or serve a model.
- **Model registry** — A catalog for storing model versions, metadata, and lifecycle or approval status.
- **Multi-tenancy** — Serving multiple customers or workloads on shared infrastructure while maintaining appropriate isolation.
- **Node pool** — A group of cluster nodes managed together with shared configuration and capacity characteristics.
- **Observability** — The ability to understand system behavior from its outputs, commonly logs, metrics, and traces.
- **Orchestration** — Coordinating the deployment, scheduling, and lifecycle of services or workloads.
- **Parameter server** — A service that stores and distributes model parameters during distributed training.
- **Pod** — The smallest deployable unit in Kubernetes, containing one or more closely related containers.
- **Quantization** — Reducing the precision used for model weights or activations to lower memory use or improve execution speed.
- **Rate limiting** — Restricting request volume over time to protect a service and allocate capacity fairly.
- **Retrieval-augmented generation** — A pattern that retrieves relevant external information and supplies it as context to a generative model.
- **Replication** — Keeping multiple copies of data or service instances to support availability or scale.
- **Rollback** — Returning a deployment or configuration to a previously known version.
- **Service-level objective** — A measurable reliability or performance target for a service over a defined period.
- **Service mesh** — Infrastructure that manages service-to-service communication, often including traffic policy and telemetry.
- **Shadow deployment** — Sending copies of production traffic to a new version for evaluation without using its responses for users.
- **Stateful workload** — A workload that depends on persistent identity or data across restarts or rescheduling.
- **Taint and toleration** — Kubernetes scheduling controls that repel workloads from selected nodes unless they explicitly tolerate the restriction.
- **Token** — A unit of text processed by a language model; tokens may represent words, word fragments, or punctuation.
- **Tracing** — Recording the path and timing of a request as it travels across services.
- **Vector database** — A database designed to store and search vector representations, often by similarity.
- **Vertical scaling** — Increasing the resources, such as CPU or memory, assigned to a single node or instance.
- **Virtual private cloud** — A logically isolated network environment in a cloud provider.
- **Warm pool** — A set of pre-initialized instances kept ready to reduce startup delay when capacity is needed.
- **Workload identity** — A verifiable identity assigned to software workloads for authentication and access control.
- **Zero-downtime deployment** — A deployment strategy intended to keep the service available while a new version is introduced.
- **Zero trust** — A security approach that continuously verifies access rather than relying on network location alone.
