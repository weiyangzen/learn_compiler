# Research: sources/binutils-gdb/gdb/ada-lang.h

Source group: `group-000276-6db9cd109c61`
Grouped report: `Docs/researches/groups/group-000276-6db9cd109c61_research.md`

## `sources/binutils-gdb/gdb/ada-lang.h`
Purpose: central Ada-language interface for GDB. It exposes parser, symbol lookup, type/value decoding, printing, overload resolution, exception catchpoints, and tasking APIs used across the Ada support files.

Important symbols/configuration:
- `ADA_KNOWN_RUNTIME_FILE_NAME_PATTERNS` and `ADA_KNOWN_AUXILIARY_FUNCTION_NAME_PATTERNS` hard-code regex filters for runtime files and compiler-generated functions.
- Safety limits: `MAX_ENCLOSING_FRAME_LEVELS` and `MAX_RENAMING_CHAIN_LENGTH`.
- Core enums/structs: `ada_renaming_category`, `ada_exception_catchpoint_kind`, `ada_task_info`, `ada_exc_info`, `ada_opname_map`.

Dependencies/integration:
- Pulls in `value.h`, `gdbtypes.h`, `breakpoint.h`; most declarations are implemented in `ada-lang.c`, `ada-typeprint.c`, `ada-tasks.c`, `ada-exp.y`.
- Defines the public contract that Ada printing, expression parsing, task listing, and symbol resolution depend on.

Risks:
- Heavy reliance on GNAT naming/layout conventions (`ada_decode`, `ada_encode`, parallel types, variant helpers); mismatched debug info can break many callers.
- Runtime file/function filters are compile-time macros, not configurable.
- Several APIs assume target/runtime cooperation, especially task PTID computation and exception/task metadata.

Study notes:
- Read this as the Ada support map: arrays/descriptors, variants/tagged types, symbol decoding, tasking, and catchpoints are the main subsystems.
- The header separates “decoded view” helpers from raw GDB `type`/`value` handling; that distinction matters in the implementation files.
