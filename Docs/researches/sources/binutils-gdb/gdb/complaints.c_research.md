# Research: sources/binutils-gdb/gdb/complaints.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/complaints.c`
- Purpose: thread-safe complaint/warning aggregation for symbol-reading issues, with optional suppression after a threshold.
- Important symbols/config: global `counters` map keyed by format-string pointer, `stop_whining` threshold, `complaint_mutex`; `complaint_internal`, `clear_complaints`, `re_emit_complaints`, and `complaint_interceptor`.
- Behavior: increments per-format counts under lock and suppresses output after the threshold; if a warning hook is installed, routes messages through it, otherwise prints `During symbol reading: ...`.
- Concurrency/testing: `complaint_interceptor` captures warnings from worker threads into a set for later re-emission on the main thread; selftests validate counting/suppression/reset behavior.
- Integration role: generic symbol-reading diagnostics infrastructure, not specific to the compile subsystem but adjacent in this manifest slice.
- Risks/study notes: counters are keyed by raw `const char *`, so identical text with different storage would count separately; re-emission requires main-thread context.
