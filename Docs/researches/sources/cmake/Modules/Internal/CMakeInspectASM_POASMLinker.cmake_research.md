# Research: sources/cmake/Modules/Internal/CMakeInspectASM_POASMLinker.cmake

## Purpose
This wrapper saves compiler/linker inspection results for the POASM dialect by selecting `_POASM` and delegating to the generic ASM inspect module.

## Important APIs/Data Structures
- `ASM_DIALECT="_POASM"`.
- Include target: `Internal/CMakeInspectASMLinker`.

## Control Flow
Set dialect, run generic inspection, clear dialect.

## Dependencies
- Depends on POASM-specific detection variables and the shared inspect module.

## Integration Points
- Writes the persistent POASM compiler metadata file.

## Risks
- Namespace wrapper only; no internal validation.

## Test/Build Signals
- Success updates `CMakeASM_POASMCompiler.cmake`.
