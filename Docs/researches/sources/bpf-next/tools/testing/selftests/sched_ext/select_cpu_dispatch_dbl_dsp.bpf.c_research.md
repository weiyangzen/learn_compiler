# Research: sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch_dbl_dsp.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dispatch_dbl_dsp.bpf.c`
Purpose: negative test for double direct-dispatch from a single `ops.select_cpu()` invocation. Key symbol: two back-to-back `scx_bpf_dsq_insert(... SCX_DSQ_GLOBAL ...)` calls. Integration: exit recorded via UEI for userspace verification. Study note: tests kernel enforcement of “dispatch exactly once” semantics.
