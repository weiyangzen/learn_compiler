# Research: sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch_bad_dsq.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch_bad_dsq.bpf.c`
Purpose: negative test for direct dispatch to an invalid DSQ ID in `ops.select_cpu()`. Key symbol: `scx_bpf_dsq_insert(p, 0xcafef00d, ...)`, with UEI exit recording. Integration: userspace expects an error exit. Study note: one of several small “graceful failure” probes around direct-dispatch misuse.
