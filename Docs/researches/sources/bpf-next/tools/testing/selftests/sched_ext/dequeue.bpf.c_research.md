# Research: sources/bpf-next/tools/testing/selftests/sched_ext/dequeue.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/dequeue.bpf.c`
Purpose: comprehensive state-machine test for `ops.dequeue()` semantics across terminal DSQs, user DSQs, and a BPF-internal queue. Important symbols: `test_scenario`, task-storage `task_ctx_stor`, counters for enqueue/dequeue categories, queue map `global_queue`, and callbacks `dequeue_select_cpu/enqueue/dequeue/dispatch/init_task/init`. Dependencies/integration: uses task local storage, DSQ creation, explicit `SCX_OPS_ENQ_LAST`, and BPF-side invariant enforcement via `scx_bpf_error()`. Risks/study notes: this is one of the richer semantic tests; scenario 6 explicitly handles property-change dequeues racing with internal queue dispatch, which is where subtle scheduler bugs would surface.
