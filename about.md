---
layout: page
title: About
permalink: /about/
---

I'm a senior software architect at Ford Otosan, the Ford Motor Company joint venture in Türkiye. I work on the infrastructure that runs AI models inside the company.

### What I work on now

I work on our on-prem GPU cluster and the LLM serving stack on top of it. 250 developers and their coding agents send about 25,000 requests a day to SGLang on two H200 GPUs. Agent prompts are long, around 96,000 tokens on average, but 93% of those tokens come from the prefix cache, which keeps the time to first token under a second. The same platform runs an internal chatbot for 15,000 employees. In front of the models sits a gateway I designed: for each request it decides whether the data may go to Azure OpenAI or has to stay on our own GPUs.

The cluster spans several sites and mixes H200, A100, L40S and V100 GPUs under one Kubernetes setup. I spoke about how we run it at KCD Istanbul 2026.

### Before LLMs

I spent five years on real-time computer vision in C and C++. Gözcü, an accident-detection system for the production line, handles more than 250 camera streams at under 200 ms. MobileAI lets line engineers collect data, label it and train their own quality models in four plants, with engineering review before anything goes live. Gözcü won Ford's President's Health & Safety Award in 2023, and both systems are part of the plant named a World Economic Forum Global Lighthouse in 2026.

### Open source

- Co-authored the official [YOLO11 example for Triton Inference Server in C++](https://github.com/ultralytics/ultralytics/pull/20553) in Ultralytics.
- Reported and root-caused three bugs in the [jcode](https://github.com/1jehuang/jcode/issues/908) coding agent while running it on self-hosted vLLM and SGLang. All were fixed upstream.
- Reported a production failure in [SGLang](https://github.com/sgl-project/sglang/issues/36333): on v0.5.17 a disconnected streaming client left an orphan request that ended with the detokenizer hanging and Kubernetes restarting the server. After the upstream fix I confirmed on v0.5.20, with about 45,000 production requests, that it no longer occurs.
- Reported and root-caused a bug in [TRL](https://github.com/huggingface/trl/issues/7449): prompt-completion training on Gemma 4 12B/26B/31B put the loss on the wrong tokens and dropped short answers. Fixed upstream in v1.14.2; [write-up](/2026/10/07/trl-v1-14-2-gemma-4-prompt-completion-fix.html).
- Fixed an indefinite WebSocket read hang in [edge-tts](https://github.com/rany2/edge-tts/pull/515): `receive_timeout` only applied to the HTTP upgrade handshake, not to `ws_connect()` reads, so a silent server stalled `stream()` and `save()` forever. Merged on `master`; [write-up](/2026/11/29/edge-tts-websocket-receive-timeout.html).
- Maintain [triton-server-hpa](https://github.com/uzunenes/triton-server-hpa) (GPU-based autoscaling for Triton), [k8s-ai-stack](https://github.com/uzunenes/k8s-ai-stack) (a self-hosted LLM stack on Kubernetes) and [puci](https://github.com/uzunenes/puci) (a small coding-agent harness in C).

### Contact

[me@uzunenes.com](mailto:me@uzunenes.com), [LinkedIn](https://www.linkedin.com/in/uzunenes), [GitHub](https://github.com/uzunenes).
