# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-unresolved-main.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-unresolved-main.c`
- Purpose: main-side source for symbol-resolution tests involving a local variable shadowed by an `extern` declaration.
- Important symbols/configuration: macro machinery handles optional `SYMBOL_PREFIX`; labels `cu_text_start`, `extern_block_start`, `extern_block_end`, `cu_text_end`; local `unsigned char var = 1`, inner-block `extern unsigned char var`, and `abort()` checks for values `1` and `2`.
- Dependencies/integration: pairs with `dw2-unresolved.S`, which fabricates debug info for both the local and external `var`.
- Risks/study notes: intentionally avoids relying on GCC’s emitted `extern` DIEs; label naming must match prefixed symbol conventions.
