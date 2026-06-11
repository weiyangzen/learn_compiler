# Research: sources/bcc/tests/python/test_clang.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_clang.py`
- Purpose: broad compiler/regression suite for BCC’s Clang-to-eBPF pipeline. It exercises parsing, probe-rewrite logic, map declarations, helper/macro handling, probe attachment APIs, and Python table marshaling.
- Important symbols/configuration: `TestClang`; many inline `BPF(text=...)` programs; kernel gating via `@skipUnless(kernel_version_ge(...))`; rw-engine gating via `lib.bpf_module_rw_engine_enabled()`. `redirect_stderr()` captures compiler warnings for `bpf_trace_printk` validation.
- Dependencies: `bcc.BPF`, `BPFAttachType`, `BPFProgType`, `bcc.libbcc.lib`, `ctypes`, `utils.kernel_version_ge`, kernel headers referenced inside embedded C.
- Integration role: this is the main Python-side acceptance suite for BCC’s source rewriter and loader. It covers kprobes, tracepoints, LSM probes, cgroup sockopt programs, shared/exported maps, map string formatting/scanning, array/member dereference rewriting, and error paths.
- Risks: highly environment-sensitive. Many tests depend on exact kernel versions, helpers, symbols, and LLVM/rewriter behavior; some are intentionally tolerant of compile failure (`test_probe_unnamed_union_deref`). Failures here often indicate verifier/rewriter drift, not just API breakage.
- Study notes: read it as a catalog of supported C constructs. The repeated “probe_read” cases show what BCC auto-rewrites versus what must stay explicit with `bpf_probe_read_kernel()`.
