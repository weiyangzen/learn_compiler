# Research: sources/binutils-gdb/include/gcc-interface.h

Source group: `group-000482-122a132eb353`
Grouped report: `Docs/researches/groups/group-000482-122a132eb353_research.md`

## `sources/binutils-gdb/include/gcc-interface.h`
Purpose: generic base ABI for GCC front ends used by GDB/libcc1. Important symbols: opaque ids `gcc_type`, `gcc_decl`, `gcc_address`; API version enum `GCC_FE_VERSION_0/1`; `gcc_base_vtable` methods for argument setup, source file, print callback, compilation, verbosity, driver/triplet selection, and destruction; `gcc_base_context`; `gcc_type_array`; wrapper symbol name `GCC_FE_WRAPPER_FUNCTION`. Integration role: common substrate inherited by both C and C++ front-end context structs. Risks/study notes: version 0 and version 1 methods coexist for compatibility, so users must gate by `version` before calling newer entries.
