# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-cu-size.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-cu-size.S`
This is a minimal DWARF v2 file crafted to stress inter-CU/reference-boundary logic near the CU end. Important symbols are the `noloc` variable, `Ltype_const_int`, `Ltype_int`, and the use of `DW_FORM_ref_udata` for the const-type reference. It integrates as a binary-layout regression rather than a runtime program. The main risk is hidden intent: correctness depends on byte distances around `initial_length_size`, so the interesting part is exact CU sizing, not the trivial language model.
