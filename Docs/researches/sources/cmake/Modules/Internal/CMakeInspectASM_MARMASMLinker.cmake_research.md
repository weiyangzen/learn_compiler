# Research: sources/cmake/Modules/Internal/CMakeInspectASM_MARMASMLinker.cmake

## Purpose
This wrapper reruns the generic ASM inspection path for the `_MARMASM` dialect so detected compiler/linker information is persisted.

## Important APIs/Data Structures
- `ASM_DIALECT="_MARMASM"`.
- Include of `Internal/CMakeInspectASMLinker`.

## Control Flow
Set dialect, include generic inspection logic, clear dialect.

## Dependencies
- Depends on the generic ASM inspect module and the `_MARMASM` compiler/linker variables.

## Integration Points
- Produces the persistent compiler info file for ARM MASM dialect support.

## Risks
- Thin namespace selector only.

## Test/Build Signals
- Success rewrites `CMakeASM_MARMASMCompiler.cmake` in the platform info directory.
