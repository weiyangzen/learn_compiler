# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarfreloc2.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarfreloc2.s`
Purpose: companion DWARF2 test that references `.dwarfreloc1.0.2` via `DW_FORM_ref_addr` instead of a CU-local ref. It depends on `dwarfreloc1.s` exporting that debug DIE label and on correct relocation in `.debug_info`; integration role is cross-object debug reference validation. Risk/study note: this is specifically about inter-CU/inter-object debug references, not runtime code.
