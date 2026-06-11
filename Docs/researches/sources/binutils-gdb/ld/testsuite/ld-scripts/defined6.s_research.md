# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/defined6.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/defined6.s`
Purpose: mixed symbol-state input with absolute `defined==1`, undefined global `undef`, common `common`, weak absolute `weak==2`, weak undefined `undefweak`, and a `.dc.a undefweak` relocation. Integration role: gives linker-script logic a broad matrix of symbol kinds for `DEFINED`, `PROVIDE`, or weak-resolution tests. Risk: this file is dense but the symbol taxonomy is the key.
