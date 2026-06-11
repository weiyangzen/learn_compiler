# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-cp-infcall-ref-static.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-cp-infcall-ref-static.S`
This assembly injects C++ DWARF describing class `C`, static member `s`, and function `f` returning `C`, using addresses from the companion `*-main.c`. Key DIEs are `DW_TAG_class_type`, `DW_TAG_member` with `DW_AT_declaration` and `DW_AT_external`, and `DW_TAG_subprogram` for `f`. Integration role is to make GDB reason about a static class member reference during inferior calls while executable code comes from the C file. Risk is that the source/ABI mismatch is deliberate, so only the explicit labels and DWARF relationships are trustworthy study points.
