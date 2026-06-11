# Research: sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-value.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-value.c`
Broad C/C++ value fixture with struct/union/enum types, typedef `PTR`, function pointers `fp1`/`fp2`, arrays, strings with embedded bytes, pointer variables, and optional polymorphic C++ objects plus `ptr_ref(int*& )`. It integrates as a general-purpose value inspection target for Guile, with notable risks around C++-only branches and string/encoding edge cases.
