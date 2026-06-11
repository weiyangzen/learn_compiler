# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_writable_test_run.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/raw_tp_writable_test_run.c`
- Purpose: checks that an attached writable raw tracepoint can affect another program’s `bpf_prog_test_run_opts()` execution, then that behavior disappears after detach.
- Key symbols/config: writable trace program stores `42` into tracepoint buffer and returns; socket-filter test program returns `0`; after attaching to `bpf_test_finish`, first test-run is expected to return `42`, second (after closing tp FD) to return `0`.
- Dependencies/integration: direct `bpf_prog_load()`, `bpf_raw_tracepoint_open()`, test-run over a socket-filter program, verifier log options.
- Risks/study notes: marked `serial_` because it conflicts with other tests; it relies on global tracepoint side effects during test-run.
