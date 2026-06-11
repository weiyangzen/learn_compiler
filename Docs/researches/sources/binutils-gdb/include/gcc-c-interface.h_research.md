# Research: sources/binutils-gdb/include/gcc-c-interface.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/gcc-c-interface.h`
Purpose: concrete C front-end interface wrapper around the generic GCC/GDB libcc1 ABI. Important symbols: API version enum through `GCC_C_FE_VERSION_2`, qualifier and symbol-kind enums, oracle request/callback types, `gcc_c_fe_vtable` with `set_callbacks` plus methods expanded from `gcc-c-fe.def`, `gcc_c_context`, and loader symbols `GCC_C_FE_LIBCC`/`GCC_C_FE_CONTEXT`. Dependency: includes `gcc-interface.h` and consumes `gcc-c-fe.def`. Integration role: GDB uses it to lazily materialize symbols/types and ask GCC to compile C expressions. Risk: the interface must remain valid C and C++; callback contracts are subtle because symbol lookup and address resolution are split.
