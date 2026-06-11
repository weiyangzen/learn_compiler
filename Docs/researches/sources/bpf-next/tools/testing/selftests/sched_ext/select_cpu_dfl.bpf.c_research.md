# Research: sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/select_cpu_dfl.bpf.c`
Purpose: checks that default `ops.select_cpu()` dispatches directly to local CPUs when possible, bypassing `ops.enqueue()` for the test tasks. Key symbols: `saw_local`, `task_is_test()`, enqueue callback inspecting idle cpumask and then always inserting global. Integration: userspace forks many children named by executable so BPF can detect them via `comm`. Study note: `saw_local` becoming true would indicate unexpected enqueue involvement on an idle local path.
