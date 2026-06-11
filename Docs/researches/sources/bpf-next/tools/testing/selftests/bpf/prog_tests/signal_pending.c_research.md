# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/signal_pending.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/signal_pending.c`
- Purpose: verifies that long-running `BPF_PROG_TEST_RUN` execution can be interrupted by a pending signal rather than spinning indefinitely.
- Key symbols/config: synthesizes a 4096-insn mostly-noop program, sets `repeat = 0xffffffff`, arms `ITIMER_REAL` for 100 ms, runs the program for both `SOCKET_FILTER` and `FLOW_DISSECTOR`, and asserts `topts.duration <= 500ms`.
- Dependencies/integration: direct program loading via `bpf_test_load_program()`, `setitimer`, `sigaction`.
- Risks/study notes: intentionally coarse-grained timing threshold; it checks responsiveness to pending signals, not a specific errno/retval.
