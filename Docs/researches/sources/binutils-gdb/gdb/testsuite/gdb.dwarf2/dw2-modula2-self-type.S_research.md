# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-modula2-self-type.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-modula2-self-type.S`
This hand-written Modula-2 DWARF models a self-referential procedure type: subroutine type `t` takes a parameter of pointer-to-`t`, and variable `v` has that pointer type. Important symbols are DIE labels `die210`, `die215`, `die21b`, `die221`, data symbol `v`, and `DW_LANG_Modula2`. Integration role is to test self-referential type graph handling in non-C-family language support. Risk/study note: recursive type resolution is the key edge case, while the runtime data is trivial.
