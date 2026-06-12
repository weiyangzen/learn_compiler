# Research: sources/gcc/gcc/ada/targext.c

## Purpose
This file publishes target-specific filename suffixes for GNAT tools and runtime code: object files, executables, and debuggable images.

## Important APIs/data structures
- Exports three global string pointers: `__gnat_target_object_extension`, `__gnat_target_executable_extension`, and `__gnat_target_debuggable_extension`.
- Uses `TARGET_OBJECT_SUFFIX` and `TARGET_EXECUTABLE_SUFFIX`, with `.o` and empty-string fallbacks.

## Control flow
- No runtime branching beyond static initialization. Compile-time selection of GCC target headers determines the string values.

## Dependencies
- Includes GCC target configuration headers (`tconfig.h`/`tsystem.h` or `config.h`/`system.h`, plus `tm.h` when not standalone).
- Must be compiled with `IN_GCC` semantics to see target macros, as the file comment notes.

## Integration points
- Shared by compiler, binder, runtime library, and related GNAT tools that need target file naming conventions without duplicating target conditionals.

## Risks
- Incorrect compile context or missing target macros would silently fall back to generic suffixes, potentially breaking toolchain interoperability.
- The exported globals are simple strings, so downstream code assumes these macros fully describe all target naming needs.

## Test/build signals
- Included in `LIBGNAT_OBJS` via `Makefile.rtl`, indicating it is runtime-linked data rather than a compiler-only helper.
- Validation is mostly integration-level: generated object/executable names must match the target toolchain.
