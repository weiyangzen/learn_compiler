# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-single-line-discriminators.S

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-single-line-discriminators.S`
- Purpose: hand-edited clang assembly demonstrating multiple line-table discriminator values for a single source line inside a loop.
- Important symbols/configuration: global `x`, local loop variable `i`, and `main`; `.loc` directives on line 28 carry discriminators `4`, `2`, and `3`; debug info includes one local variable DIE and one global variable DIE.
- Dependencies/integration: companion C file gives the original source; this file provides the exact line/discriminator structure GDB should step through.
- Risks/study notes: stepping behavior is sensitive to discriminator handling; empty `.debug_line` payload placeholder at end means line content is encoded via `.loc` in emitted sections, not manually listed.
