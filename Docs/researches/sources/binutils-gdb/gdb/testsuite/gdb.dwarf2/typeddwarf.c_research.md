# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/typeddwarf.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/typeddwarf.c`
This is the source-side specification for the typed-DWARF test, with DejaGNU directives (`dg-do`, `dg-options`) and inline `gdb-test` / `xfail-gdb-test` annotations that define expected debugger values at specific source lines. Key symbols are `vv`, `f1`-`f4`, and the local variables exercising numeric conversions, reinterpretation, ternary selection, decimal floating types, and optimized expressions; it depends on GCC support for `_Decimal32/64/128`, optimization, and debug info quality, and the main study point is that the source is intentionally simple while the real test surface is the DWARF emitted for optimized locals.
