# Research: sources/bpf-next/tools/testing/selftests/sched_ext/cyclic_kick_wait.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/cyclic_kick_wait.c`
Purpose: userspace side of the cyclic wait test; pins workers to three CPUs and ensures the scheduler survives 5 seconds of sustained enqueue traffic. Key symbols: `worker_ctx`, `worker_fn()` with `sched_yield()`, `join_worker()` with timed join, `run()` selecting first three allowed CPUs and wiring rodata. Dependencies/integration: pthreads, affinity APIs, generated skeleton, and UEI exit state. Risks/study notes: skips if fewer than three CPUs are available; failure is defined as scheduler exit, not detailed throughput validation.
