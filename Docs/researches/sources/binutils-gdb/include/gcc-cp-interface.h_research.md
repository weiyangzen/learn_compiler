# Research: sources/binutils-gdb/include/gcc-cp-interface.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/gcc-cp-interface.h`
Purpose: public C/C++-compatible declaration of the C++ libcc1 API. Important symbols: opaque ids `gcc_utempl` and `gcc_expr`, template-argument and function-argument array structs, extensive `gcc_cp_symbol_kind` flag space combining symbol classes, access bits, and function/field/enum/class/baseclass modifiers, callback types, `gcc_cp_fe_vtable` expanded from `gcc-cp-fe.def`, context struct, and loader macros for `libcc1.so`. Dependencies: `gcc-interface.h` plus `gcc-cp-fe.def`. Integration role: GDB uses this to reconstruct namespace/class/template state and compile C++ expressions against debug info. Risk: the overloaded enum-as-bitfield design is dense; callers must combine only flag subsets appropriate to the symbol kind.
