# Research: sources/bpf-next/tools/testing/selftests/sched_ext/non_scx_kfunc_deny.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/non_scx_kfunc_deny.c`
Purpose: userspace harness expecting `non_scx_kfunc_deny__load()` to fail. Integration: simple open/load/destroy without attach; pass means verifier rejection happened. Study note: protects context-sensitive kfunc namespace from cross-program leakage.
