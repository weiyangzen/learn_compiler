# Research: sources/bpf-next/tools/testing/selftests/sched_ext/total_bw.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/total_bw.c`
Purpose: verifies `total_bw` values in `/sys/kernel/debug/sched/debug` stay consistent across CPUs before loading, while loaded, and after unloading a minimal scheduler. Important symbols: `total_bw_ctx`, CPU stress generation, `read_total_bw_values()`, `verify_total_bw_consistency()`, `fetch_verify_total_bw()`. Dependencies/integration: requires readable debugfs scheduler diagnostics, pthreads, and the minimal scheduler skeleton for attach/unattach. Risks/study notes: performance/timing sensitive and debugfs-format dependent; it only checks numeric consistency, not correctness of the absolute bandwidth value.
