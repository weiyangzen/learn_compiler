# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus.c`
Large mixed C/C++ compile-expression surface: macros, enums, vector types, forward-declared unions, a complex `struct_type`, globals, shadowed locals, VLAs, classes with virtual bases (`Multiple`, `VirtualOnly`, `VirtualBase`, `Foo`), and a breakpoint at `func_static(0)`. It integrates as a broad regression bed for expression compilation, symbol shadowing, C++ member access, and type conversion. Risks are numerous but intentional: VLA scope, multiple inheritance ABI, anonymous temporaries, and shadowed symbol resolution.
