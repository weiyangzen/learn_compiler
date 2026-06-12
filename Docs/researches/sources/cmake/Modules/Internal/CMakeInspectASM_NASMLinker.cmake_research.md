# Research: sources/cmake/Modules/Internal/CMakeInspectASM_NASMLinker.cmake

## Purpose
This wrapper persists learned compiler/linker information for NASM by invoking the generic ASM inspection logic in the `_NASM` namespace.

## Important APIs/Data Structures
- Sets `ASM_DIALECT="_NASM"`.
- Includes `Internal/CMakeInspectASMLinker`.

## Control Flow
Dialect is selected, the generic inspect module runs, and the selector is cleared afterward.

## Dependencies
- Depends on NASM-specific detection state and the generic ASM inspect module.

## Integration Points
- Produces the stored NASM compiler info file for later configure runs.

## Risks
- All real behavior is external to this wrapper.

## Test/Build Signals
- Successful execution writes `CMakeASM_NASMCompiler.cmake`.
