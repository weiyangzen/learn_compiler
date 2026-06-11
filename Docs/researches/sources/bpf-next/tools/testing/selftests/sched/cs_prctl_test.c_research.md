# Research: sources/bpf-next/tools/testing/selftests/sched/cs_prctl_test.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched/cs_prctl_test.c`
Purpose: exercises `prctl(PR_SCHED_CORE, ...)` core-scheduling cookie creation, sharing, and invalid-argument behavior across process, thread-group, and process-group scopes. Important symbols: fallback `gettid()`, local definitions for `PR_SCHED_CORE*`, `child_args`, `create_processes()/create_threads()`, `get_cs_cookie()`, `validate()`. Dependencies/integration: uses `clone()` heavily, pipe-based child TID handoff, and assumes core scheduling support; output is diagnostic rather than kselftest-harness based. Risks/study notes: one global `child_func_process_stack` is reused for every `clone()`ed process, which is notable; cleanup kills children on error, and the test doubles as a manual exploration tool via `-P/-T/-d/-k`.
