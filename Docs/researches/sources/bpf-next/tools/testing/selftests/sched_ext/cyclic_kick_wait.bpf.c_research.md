# Research: sources/bpf-next/tools/testing/selftests/sched_ext/cyclic_kick_wait.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/cyclic_kick_wait.bpf.c`
Purpose: stress test for `SCX_KICK_WAIT` forward progress under a deliberate 3-CPU wait cycle. Key symbols: volatile CPU selectors `test_cpu_a/b/c`, counters `nr_enqueues`/`nr_wait_kicks`, `target_cpu()`, enqueue callback that rings A→B→C→A, and `timeout_ms = 1000U`. Dependencies/integration: relies on SCX kick semantics and UEI recording for watchdog exits. Risks/study notes: kthreads are special-cased to local/preempt inserts so test pressure comes from userspace workers only.
