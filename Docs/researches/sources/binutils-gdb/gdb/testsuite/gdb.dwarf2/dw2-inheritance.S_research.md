# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inheritance.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-inheritance.S`
Purpose is to test `DW_TAG_inheritance` where `DW_AT_data_member_location` is encoded as a constant data form, matching GCC PR debug/40659. Important symbols are classes `base` and `inherited`, with `inherited` containing one inheritance DIE referring to `base` and offset `0`. Integration role is a focused C++ layout regression for base-class offset decoding. Study note: the file is intentionally tiny, so any failure points straight at inheritance-offset parsing rather than name lookup or member layout.
