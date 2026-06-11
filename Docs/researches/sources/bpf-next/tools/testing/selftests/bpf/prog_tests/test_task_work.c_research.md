# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_task_work.c

Source group: `group-004588-2d7aae2a85ac`
Grouped report: `Docs/researches/groups/group-004588-2d7aae2a85ac_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/test_task_work.c`
- Purpose: tests BPF task-work support by attaching perf-event programs that enqueue task work and write user-pointer-derived data into different map types.
- Key symbols: `perf_event_open()`, `struct elem { char data[128]; struct bpf_task_work tw; }`, `verify_map()`, and `task_work_run(prog_name, map_name)`.
- Execution path: forks a busy child, loads only one selected program from `task_work`, sets `bss->user_ptr` to `"hello world"`, attaches that program to a perf event on the child, lets the child run/samples accumulate, waits for exit, then scans the chosen map and expects every populated element to contain the expected string. Final subtest dispatches `task_work_fail`.
- Dependencies/integration: relies on perf events, BPF task-work ABI, map iteration via `bpf_map__lookup_elem()`, and two skeleton families (`task_work`, `task_work_fail`).
- Risks/study notes: skips gracefully when CPU cycle perf events are unsupported; `verify_map()` treats “no processed values” as failure, so the test needs actual sampled task work to have fired.
