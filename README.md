It's a live, active area right now — that's both good and bad news for a thesis.

Good news: You're right that it's relevant. There's a real industry push toward LLM agents managing Kubernetes clusters, with tools like agentgateway (a Kubernetes-native AI/MCP gateway with policy enforcement) and research like GenKubeSec and KubeGuard (LLM-based misconfig detection/hardening) showing production interest in Kubernetes-native control planes that enforce policy on AI tool calls, alongside academic work on LLM-based Kubernetes misconfiguration detection and hardening. 
Medium
arxiv
 There's also an industrial experience report from mid-2026 on LLM agents doing AIOps on Red Hat OpenShift, which confirms enterprises are actively experimenting with exactly this.

The risk: "LLM talks to k8s API, but can't delete things" as a topic, on its own, is too broad and too close to what commercial tools (agentgateway, OpenClaw-style guardrail setups) already ship. A thesis committee will ask "what's novel here that isn't just wrapping kubectl with an allowlist?"

To make it thesis-worthy, I'd narrow toward one specific research contribution rather than a full platform build. A few directions that would sharpen it:

Permission/guardrail model itself — design a policy layer (RBAC-aware, intent-classification-based) that decides which LLM-proposed actions are safe to auto-execute vs. require human approval, and evaluate it (false-positive/negative rate on destructive actions) rather than just building a demo.
Evaluation-focused: benchmark how reliably LLMs avoid destructive actions vs. how well guardrail layers catch mistakes the LLM guardrails/prompting alone miss — i.e., prompt-based restriction vs. enforced RBAC/CRD-based restriction as two mitigation layers, compared empirically.
Explainability/audit angle — how do you log and justify why an LLM took (or refused) an action, given k8s' complexity — useful for a systems + trust angle.
