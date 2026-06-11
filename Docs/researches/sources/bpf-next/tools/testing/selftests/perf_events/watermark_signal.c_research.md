# Research: sources/bpf-next/tools/testing/selftests/perf_events/watermark_signal.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/perf_events/watermark_signal.c`
Purpose: checks that a watermark-triggered perf event sends `SIGIO` and interrupts a blocking `waitpid()` during child context-switch activity. Important symbols: `handle_sigio()`, `do_child()`, perf attr setup with `PERF_COUNT_SW_DUMMY`, `watermark`, `context_switch`, `wakeup_watermark = 1`, and async fd signal setup via `FASYNC`/`F_SETOWN`/`F_SETSIG`. Dependencies/integration: requires `perf_event_open`, mmap of the perf control page, and signal-driven I/O semantics. Risks/study notes: the expected synchronization point is `waitpid(..., WSTOPPED)` being interrupted by `SIGIO`, so spurious scheduling/timing issues can make diagnosis noisy.
