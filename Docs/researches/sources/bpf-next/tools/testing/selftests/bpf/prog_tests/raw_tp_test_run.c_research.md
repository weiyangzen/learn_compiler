# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_test_run.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_test_run.c`
- Purpose: validates `BPF_PROG_TEST_RUN` for raw tracepoint programs, including per-CPU execution and argument sizing.
- Key symbols/config: attached program observes task rename via `/proc/self/comm`; then test-runs `rename` with `ctx_in = args`, `BPF_F_TEST_RUN_ON_CPU`, checks too-small `ctx_size_in` failure, iterates all online CPUs, and verifies invalid-CPU/flag errors (`ENXIO`, `EINVAL`).
- Dependencies/integration: `test_raw_tp_test_run.skel.h`, CPU mask parsing, `/proc/self/comm`, raw tracepoint attach plus test-run path.
- Risks/study notes: good reference for test-run CPU semantics; BPF side stores selected CPU in `skel->data->on_cpu`.
