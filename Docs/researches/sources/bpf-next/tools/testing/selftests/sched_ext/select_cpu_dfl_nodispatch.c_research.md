# Research: sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl_nodispatch.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl_nodispatch.c`
Purpose: userspace harness asserting the nodispatch path eventually uses local DSQs. Key check: after many children, `skel->bss->saw_local` must be true. Integration: same structure as other fork-heavy CPU selection tests. Study note: complements `select_cpu_dfl.c` by proving the alternate contract works.
