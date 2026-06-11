# Research: sources/binutils-gdb/gdb/testsuite/gdb.base/whatis-ptype-typedefs.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.base/whatis-ptype-typedefs.c`
Dedicated typedef surface for `whatis`/`ptype`, using macro `DEF(base)` to generate a typedef variable, a typedef-of-typedef, and a second variable for many categories: scalars, enums, structs, unions, arrays, wrappers, function pointers, and C++ method pointers under `__cplusplus`. It integrates purely through emitted type graphs and symbol names. Main risk is language-mode dependence: the C++ namespace/member-pointer part only exists in C++ builds.
