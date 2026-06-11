# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/dw2-ref-missing-frame.S

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/dw2-ref-missing-frame.S`
Handwritten DWARF fixture describing two functions: one with no `DW_AT_frame_base` and locals still using `DW_OP_fbreg`, and one with a self-referential/looping frame base. It is the actual test core for MI behavior around bad or missing frame-base references; risks are deliberate malformed-debug-info semantics and high sensitivity to DWARF parser changes.
