# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-amd64.s

Source group: `group-000376-0a9abed76bce`
Grouped report: `Docs/researches/groups/group-000376-0a9abed76bce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/unwind-on-each-insn-amd64.s`
Purpose: richer AMD64 assembly unwind test including debug info sections. It defines `foo`/`bar` with partial CFI, `.loc` line mappings to `unwind-on-each-insn-foo.c`, and full `.debug_info`, `.debug_abbrev`, `.debug_aranges`, and `.debug_str` payloads. Study note: hand-authored DWARF and intentionally missing/odd CFA updates are the core of the test.
