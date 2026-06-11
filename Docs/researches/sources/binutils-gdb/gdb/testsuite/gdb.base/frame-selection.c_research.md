# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/frame-selection.c

Source group: `group-000372-3db21322c0dd`
Grouped report: `Docs/researches/groups/group-000372-3db21322c0dd_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/frame-selection.c`
Purpose: varied call-stack shapes for frame selection tests, including recursion and tail-call/noreturn behavior. Key symbols/config: `frame_1`, `frame_2`, `recursive`, `func_that_never_returns` marked `noreturn`, `func_that_tail_calls`. Dependencies/integration: `exit(0)` ends via tail-call path. Risks/study notes: debugger must handle normal frames, recursive duplicates, and optimized-away tail-call frames.
