# Research: sources/bpftrace/src/ast/passes/ap_probe_expansion.cpp

Source group: `group-004688-c83b6963ff97`
Grouped report: `Docs/researches/groups/group-004688-c83b6963ff97_research.md`

## `sources/bpftrace/src/ast/passes/ap_probe_expansion.cpp`
- Purpose: analyzes attach points for expansion strategy, optionally merges matching kprobe/kretprobe pairs into session probes, then expands attach points and multi-attach probes.
- Important symbols/config: `ExpansionAnalyser` chooses `ExpansionType::{NONE,FULL,MULTI,SESSION}` using probe type, wildcards, language, feature flags (`has_kprobe_multi`, `has_uprobe_multi`, `has_kprobe_session`), and special cases like `__builtin_probe`; `SessionExpander` merges eligible kprobe+kretprobe pairs into an `IfExpr(__session_is_return, ...)`; `ProbeAndApExpander` expands attach points via `ProbeMatcher` and enforces `max_bpf_progs`.
- Dependencies: AST cloning/building, `ProbeMatcher`, feature detection on `BPFtrace`, `FunctionInfo`, wildcard helpers.
- Integration role: this sits between parsed attach points and later semantic/codegen passes, turning abstract/wildcarded probes into concrete or multi-attach forms while keeping program-count limits and session optimization.
- Risks: session expansion only handles exact single-match kprobe/kretprobe pairs; attach-point mutation and probe erasure are order-sensitive; wildcard target expansion for uprobes groups by expanded target and resets function names, which is subtle state rewriting.
- Study notes: read in three phases: decision (`ExpansionAnalyser`), kprobe-session merge (`SessionExpander`), physical AST duplication (`ProbeAndApExpander`). `ExpansionResult` is the persistent side channel later passes can inspect.
