# Research: sources/cmake/Modules/Internal/CMakeASM_POASMLinkerInformation.cmake

## Purpose
This wrapper activates the `_POASM` dialect so the generic ASM linker-information logic can configure Pelles C assembler support.

## Important APIs/Data Structures
- `ASM_DIALECT="_POASM"`.
- Include of `Internal/CMakeASMLinkerInformation`.

## Control Flow
Set dialect, include the shared loader, then unset the selector.

## Dependencies
- Depends on the generic ASM linker-information file and POASM-specific compiler/linker variables.

## Integration Points
- Provides the POASM-specific variable namespace for linker configuration.

## Risks
- No local validation; silent fallback behavior comes from the shared loader.

## Test/Build Signals
- Expected marker is `CMAKE_ASM_POASM_LINKER_INFORMATION_LOADED`.
