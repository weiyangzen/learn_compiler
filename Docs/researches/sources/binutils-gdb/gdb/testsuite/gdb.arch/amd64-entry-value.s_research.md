# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value.s

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value.s`
Purpose: compiler-generated assembly/DWARF snapshot for `amd64-entry-value.cc`. Important symbols: optimized code for every helper in the C++ source, dozens of `DW_TAG_GNU_call_site` records, `DW_OP_GNU_entry_value`, `DW_OP_GNU_regval_type`, reference/data-value encodings, and location lists `LLST0..50`; all `breakhere*` labels survive as assembly anchors. Dependencies: GDB’s DWARF parser more than runtime behavior. Integration role: the real fixture used to test entry-value reconstruction under heavy optimization. Risks/study notes: extremely dense and brittle; best studied by cross-referencing the C++ source and the specific DWARF ops near each stop label.
