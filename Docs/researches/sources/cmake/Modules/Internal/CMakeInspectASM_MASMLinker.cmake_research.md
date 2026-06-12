# Research: sources/cmake/Modules/Internal/CMakeInspectASM_MASMLinker.cmake

## Purpose
This wrapper runs generic ASM compiler/linker inspection for the MASM dialect and persists the result.

## Important APIs/Data Structures
- `ASM_DIALECT="_MASM"`.
- Includes `Internal/CMakeInspectASMLinker`.

## Control Flow
The file only brackets the shared inspection include with MASM dialect selection.

## Dependencies
- Depends on MASM-scoped compiler/linker variables and the generic inspection module.

## Integration Points
- Generates the stored MASM compiler info file used on later CMake runs.

## Risks
- No local logic beyond namespace selection.

## Test/Build Signals
- Success updates `CMakeASM_MASMCompiler.cmake`.
