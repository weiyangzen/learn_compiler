# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_tailcall.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lsm_tailcall.c`
Purpose: tests tail calls from an LSM entry program through a `BPF_MAP_TYPE_PROG_ARRAY`. `lsm_kernfs_init_security_entry` does `bpf_tail_call_static(ctx, &jmp_table, 0)` toward a second program. Study note: the interesting part is program-type compatibility for tail-call targets, not the trivial return bodies.
