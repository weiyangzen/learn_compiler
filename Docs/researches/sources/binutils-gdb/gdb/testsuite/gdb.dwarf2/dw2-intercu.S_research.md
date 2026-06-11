# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-intercu.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-intercu.S`
This file contains two compilation units in one `.debug_info`, with CU1’s `func_cu1` type pointing via `DW_FORM_ref_addr` to a type DIE in CU2. Important symbols are `Ltype_int1_in_cu1`, `Ltype_int2_in_cu2`, constants `one`/`two`, and separate abbrev tables for the two CUs. Integration role is an explicit inter-CU reference regression. Study note: the paired unique type names `int1` and `int2` are deliberate breadcrumbs for verifying which CU GDB actually resolves.
