# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-inline.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-inline.S`
Purpose: preserved optimized assembly/DWARF fixture for entry-value reconstruction when an inlined function (`fn2`) exists only in debug info. Important symbols: machine-code `fn1`, `fn3`, `main`; DWARF DIEs for abstract `fn2`, an inlined-subroutine instance, GNU call-site records, and location lists `LLST0..2` using `DW_OP_GNU_entry_value`. Dependencies: GDB’s DWARF reader rather than runtime libraries. Integration role: freezes a specific optimization/debug-info shape so the test is stable across host compilers. Risks/study notes: hand-reading requires correlating source lines, labels like `LVL*`, and raw DWARF sections.
