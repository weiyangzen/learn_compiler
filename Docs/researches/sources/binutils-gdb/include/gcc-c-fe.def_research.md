# Research: sources/binutils-gdb/include/gcc-c-fe.def

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/gcc-c-fe.def`
Purpose: macro-driven declaration list for the libcc1 C front-end API exposed between GCC and GDB. Important content: method inventory for symbol/type construction (`build_decl`, `bind`, `tagbind`, pointer/record/union/enum/function/array/qualified/complex/vector types), constant creation, builtin scalar types, error reporting, and versioned evolution (`int_type_v0`/`float_type_v0`, `finish_record_with_alignment`). Dependency/integration: included by `gcc-c-interface.h` with `GCC_METHOD*` macros to generate a vtable layout; method order is ABI-significant. Risks/study notes: comments document semantic contracts more than types do, and adding/reordering entries would break binary compatibility.
