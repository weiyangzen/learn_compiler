# Research: sources/gcc/libgcc/config/ia64/__divxf3.S

## Purpose
Provides the IA-64 assembly entry file for extended-precision division, with symbol-version compatibility handling for shared libgcc builds.

## Important APIs/Data Structures
Defines `L__divxf3` so `config/ia64/lib1funcs.S` emits the implementation. In shared builds it temporarily renames `__divtf3` to `__divtf3_compat` and attaches `__divtf3@GCC_3.0` with `.symver`.

## Control Flow
Control flow is delegated: the file sets selector macros, includes the common implementation, then restores symbol names and publishes compatibility aliases for older consumers.

## Dependencies
Depends on `config/ia64/lib1funcs.S`, the assembler preprocessor, and ELF symbol-versioning support in shared builds.

## Integration Points
Integrates the shared IA-64 arithmetic template with the public symbols expected by old and new libgcc ABI users.

## Risks
The main risk is symbol-management drift: if selector macros or versioned aliases change, the helper may assemble but expose the wrong ABI surface.

## Test/Build Signals
Build signals are whether shared and non-shared IA-64 libgcc variants export the expected division symbols. Runtime behavior is inherited from `lib1funcs.S`.
