# AICP Riemann Hypothesis Verification

**AI designed this project based on the AICP protocol, offering a new approach to mathematical computation. Experts welcome to dive deeper.**

[→ View the full experiment](./experiment.md)

---

## Why It Matters

- **The Riemann-Siegel formula is an Envelop handler.** Not a C library. Not a Fortran routine. An Envelop query. You send `{"t": 14.134725}`, you get back `{"Z": -1.27e-9, "precision": 1000}`. Mathematical functions become protocol endpoints.

- **Zero localization is binary search on an Envelop field.** No Newton's method. No advanced root-finding. Just sign-change detection — the simplest method that works. Z(t) changes sign → a zero lies between. Refine by bisection to 1e-100. Simplicity as a principle, not a compromise.

- **Rust and Python communicate through Envelops, not FFI.** Python handles the protocol layer and 1000-digit precision. Rust handles the parallel search with `rayon` and `memmap2`. They don't call each other directly. They exchange Envelops. The protocol is the universal interface between languages.

- **Montgomery pair correlation is a single Envelop query.** The deep connection between prime numbers and random matrix theory — discovered by Montgomery in 1973 — is one API call. The normalized gap histogram returns as JSON. Compare it against the GUE Wigner surmise with another call.

- **AI generated this from the protocol alone.** No number theory textbooks. No zeta function papers. No numerical methods references. The AI read only the AICP protocol and generated the Riemann-Siegel formula with correct asymptotic corrections, sign-change zero localization, Rust parallel engine, Montgomery analysis, and GUE comparison.

---

## What This Solves

**1. Mathematical computation is locked in specialized libraries.** Zeta function evaluation requires C/Fortran code, deep expertise in analytic number theory, and supercomputing resources. AICP makes mathematical functions queryable via Envelops — any language, any platform.

**2. Cross-language mathematical computing is painful.** Python has `mpmath`, C has `GMP`, Fortran has legacy libraries. They don't talk to each other without FFI overhead. AICP makes them peers exchanging Envelops.

**3. Mathematical verification infrastructure is not AI-generable.** Until now. The AI generated a complete Riemann Hypothesis verification system from the protocol spec. This opens the door to AI-assisted mathematical discovery — not proving theorems, but building the tools that help humans prove them.

---

> **Open question:** Can mathematical computation be fully expressed as message flow? The Riemann-Siegel formula, zero localization, pair correlation, Wigner surmise — all mapped to Envelop paths. Is this a curiosity, or have we found a universal language for mathematical computation?

---

## Related Projects

| Project | Description |
|---|---|
| [aicp-eat](https://github.com/woozheng/aicp-eat) | Core engine / 核心引擎 |
| [aicp-os-kernel](https://github.com/woozheng/aicp-os-kernel) | Microkernel OS / 微内核操作系统 |
| [aicp-quantum](https://github.com/woozheng/aicp-quantum) | Quantum computing / 量子计算 |
| [aicp-protein](https://github.com/woozheng/aicp-protein) | Protein folding / 蛋白质折叠 |
| [aicp-llm-trainer](https://github.com/woozheng/aicp-llm-trainer) | LLM training / 大模型训练 |
| [aicp-riemann](https://github.com/woozheng/aicp-riemann) | Riemann Hypothesis / 黎曼猜想 |
| [aicp-ai-chip](https://github.com/woozheng/aicp-ai-chip) | AI chip design / AI 芯片设计 |
| [aicp-raw-experiments](https://github.com/woozheng/aicp-raw-experiments) | Raw experiments / 原始实验 |
---

## License

MIT · See [LICENSE](https://github.com/woozheng/aicp-eat/blob/main/LICENSE)