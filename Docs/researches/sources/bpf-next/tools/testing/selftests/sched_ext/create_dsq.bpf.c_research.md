# Research: sources/bpf-next/tools/testing/selftests/sched_ext/create_dsq.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/create_dsq.bpf.c`
Purpose: validates DSQ creation/destruction both globally during init and per-task during task lifecycle callbacks. Key symbols: `create_dsq_init_task`, `create_dsq_exit_task`, sleepable `create_dsq_init`, and `create_dsq_ops`. Dependencies/integration: uses `scx_bpf_create_dsq()`/`destroy_dsq()` and reports failure through `scx_bpf_error()`. Risks/study notes: `create_dsq_init()` returns `0` even after logging a DSQ creation failure in the loop, so the userspace test mainly detects catastrophic rather than fine-grained partial failures.
