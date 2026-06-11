# Research: sources/bpf-next/tools/testing/selftests/perf_events/remove_on_exec.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/perf_events/remove_on_exec.c`
Purpose: verifies `perf_event_attr.remove_on_exec` with `sigtrap` across fork/exec scenarios. Important symbols: `make_event_attr()`, `sigtrap_handler()`, fixture `remove_on_exec`, three fork/exec behavior tests plus `exec_stress`, and the `exec_child()` mode selected by `argv[0]`. Dependencies/integration: depends on fresh kernel siginfo layout, `PERF_FLAG_FD_CLOEXEC`, inherited perf events, and synchronous `SIGTRAP` delivery with `TRAP_PERF`. Risks/study notes: this file intentionally multiplexes test binary and exec helper in one executable, so the `#define main test_main` trick is central to understanding control flow.
