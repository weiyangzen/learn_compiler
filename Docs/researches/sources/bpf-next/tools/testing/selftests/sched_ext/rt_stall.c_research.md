# Research: sources/bpf-next/tools/testing/selftests/sched_ext/rt_stall.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/rt_stall.c`
Purpose: measures runtime share between an RT FIFO task and a competing EXT/FAIR task pinned to one core, ensuring EXT gets at least ~4% CPU and thus is not stalled. Important symbols: `sched_stress_test()`, `/proc/<pid>/stat` parsing in `get_process_runtime()`, readiness pipes, alternating attach/unattach of `rt_stall_ops`, and ext-server support check via `__COMPAT_struct_has_field("rq", "ext_server")`. Dependencies/integration: needs privileges for `sched_setscheduler(SCHED_FIFO)`, one-core pinning, readable `/proc`, and kselftest output APIs in addition to `scx_test.h`. Risks/study notes: timing/perf sensitive and host-intrusive; threshold-based runtime assertions are empirical, not strict functional proofs.
