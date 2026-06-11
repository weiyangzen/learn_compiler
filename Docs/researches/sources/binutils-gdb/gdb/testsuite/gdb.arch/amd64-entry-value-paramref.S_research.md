# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-paramref.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-entry-value-paramref.S`
Purpose: assembly/DWARF fixture for reference-parameter entry values, patched beyond raw compiler output. Important symbols: `_ZL3barRi.constprop.0`, `main`, globals `vv` and `p`, and a GNU call-site parameter carrying both `DW_AT_GNU_call_site_value` and patched `DW_AT_GNU_call_site_data_value` via `DW_OP_GNU_entry_value`. Dependencies: C++ ABI naming and GDB GNU-extension support. Integration role: verifies GDB can show both the incoming reference object and the dereferenced `@entry` value. Risks/study notes: the `#if 0` / patched block shows this file was intentionally edited to shape the DWARF.
