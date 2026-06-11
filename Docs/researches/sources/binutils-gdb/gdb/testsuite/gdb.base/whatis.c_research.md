# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/whatis.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/whatis.c`
Broad older `whatis` fixture containing nearly every basic/derived C type: scalars, arrays, pointers, typedef’d pointers, structs, unions, enums, functions, nested structs/unions, and linked-function-pointer members. `main` assigns or references many symbols specifically to prevent linker dead stripping. Integration role is type-printing regression coverage; risk is mostly conditional `NO_LONG_LONG` variation.
