# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_hierarchy_fentry.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/tailcall_bpf2bpf_hierarchy_fentry.c`
fentry-side hierarchy test. The fentry program on `dummy` calls `subprog_tail(ctx)` twice after `clobber_regs_stack()`, so it combines tracing context, stack clobbering, and static tail calls in one place.
