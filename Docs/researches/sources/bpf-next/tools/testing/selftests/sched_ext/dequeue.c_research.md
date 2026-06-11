# Research: sources/bpf-next/tools/testing/selftests/sched_ext/dequeue.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/dequeue.c`
Purpose: drives all seven dequeue scenarios, forks workload processes, perturbs affinity to trigger `SCX_DEQ_SCHED_CHANGE`, and validates counter deltas. Key symbols: `worker_fn()`, `affinity_hammer_fn()`, `run_scenario()`, scenario-by-scenario `SCX_EQ/GT` assertions. Dependencies/integration: depends on BPF counters in `.bss`, pthread affinity hammer, and repeated attach/detach of the same scheduler. Risks/study notes: correctness depends on enough scheduling churn within short windows; the test documents expected semantics clearly and treats BPF-side state-machine failures as authoritative.
