# Research: sources/bpftrace/tests/ap_probe_expansion.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/tests/ap_probe_expansion.cpp`
Unit tests for attach-point wildcard expansion and session merging across kprobe/kretprobe, uprobe/uprobe_multi, USDT, tracepoint, rawtracepoint, and BTF-backed fentry/rawtracepoint cases. Dependencies include the AST pass manager, mock `BPFtrace`/feature state, parser helpers, and AST matchers. Integration role: validates that probe expansion semantics preserve AST shape and feature-gated multi-attach behavior. Risks covered by the tests include wildcard no-match handling, `probe` builtin forcing full expansion, module syntax exceptions, and session collapsing of entry/return probes.
