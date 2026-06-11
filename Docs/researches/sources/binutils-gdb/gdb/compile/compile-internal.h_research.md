# Research: sources/binutils-gdb/gdb/compile/compile-internal.h

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-internal.h`
- Purpose: internal shared declarations/constants for the compile subsystem.
- Important symbols/config: wrapper-name-related macros like `COMPILE_I_SIMPLE_REGISTER_STRUCT_TAG`, `COMPILE_I_PRINT_OUT_ARG`, `COMPILE_I_EXPR_VAL`, and `COMPILE_I_EXPR_PTR_TYPE`; `GCC_TYPE_NONE` sentinel is `(gcc_type)-1`.
- Exposed services: register name mangling/demangling, `compile_file_names`, front-end factory functions for C/C++, and per-language `compute_program` entrypoints.
- Integration role: common glue used by source synthesis, object loading/running, DWARF-to-C translation, and plug-in wrappers.
- Risks/study notes: macro names are ABI-like contracts between generated source, object-loader introspection, and run-time marshaling, so renaming them is high-risk.
