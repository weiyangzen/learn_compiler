# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_overhead.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_overhead.c`
- Purpose: microbenchmark comparing task rename overhead with no BPF and with different attachment types.
- Key symbols: `MAX_CNT`, `time_get_ns()`, `test_task_rename()`, hard-coded BPF program names `prog1..prog5`, and kernel function `__set_task_comm`.
- Execution path: opens raw object `./test_overhead.bpf.o`, locates kprobe/kretprobe/raw tracepoint/fentry/fexit programs by name, loads them once, pins execution to CPU 0, runs a baseline rename loop, then attaches one program type at a time and prints events/sec.
- Dependencies/integration: uses low-level libbpf object APIs instead of skeletons, `/proc/self/comm` writes as workload, and `prctl(PR_GET_NAME/PR_SET_NAME)` to restore task name.
- Risks/study notes: benchmark prints results rather than asserting thresholds; results are workload- and system-dependent, so this is diagnostic/perf-regression oriented.
