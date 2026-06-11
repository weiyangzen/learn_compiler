# Research: sources/bpf-next/tools/testing/selftests/sched_ext/peek_dsq.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/peek_dsq.bpf.c`
Purpose: DSQ peek test covering empty peek, peek-after-insert identity, and multi-DSQ stress scanning with result export through a BPF array map. Important symbols: many global state variables, `peek_results` array map, `__COMPAT_scx_bpf_dsq_peek()`, `record_peek_result()`, `scan_dsq_pool()`, and two-phase enqueue/dispatch logic. Dependencies/integration: uses compat layer because DSQ peek may be kernel-version dependent; creates/destroys multiple DSQs in init/exit. Risks/study notes: this is stateful and debug-heavy; correctness relies on global mutable variables and sampling heuristics, so it is broader but potentially noisier than the simpler sched_ext tests.
