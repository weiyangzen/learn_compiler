# Research: sources/binutils-gdb/gdb/record-btrace.h

Source group: `group-000345-355d4bc9280d`
Grouped report: `Docs/researches/groups/group-000345-355d4bc9280d_research.md`

## `sources/binutils-gdb/gdb/record-btrace.h`
- Purpose: narrow public header for branch-trace target integration.
- Important symbols: exports `record_btrace_push_target()` and `record_btrace_get_cpu()`.
- Integration role: lets other GDB components push the btrace record target and query the currently configured decode CPU override from `set record btrace cpu`.
- Risks: API is intentionally tiny; callers must understand that `record_btrace_get_cpu()` may return `NULL` to mean “auto”.
- Study notes: almost all behavior is private to `record-btrace.c`; this header is just the cross-module entry point.
