# Research: sources/cmake/Modules/Internal/CMakeASM_MASMLinkerInformation.cmake

## Purpose
This wrapper binds the generic ASM linker-information logic to Microsoft MASM by selecting the `_MASM` dialect namespace.

## Important APIs/Data Structures
- Sets `ASM_DIALECT="_MASM"`.
- Includes `Internal/CMakeASMLinkerInformation`.

## Control Flow
Linear wrapper flow: choose the MASM dialect, run the shared loader, then unset the temporary dialect variable.

## Dependencies
- Depends on the generic ASM linker-information module and MASM-specific compiler/linker variables discovered earlier.

## Integration Points
- Feeds MASM linker settings into later compiler/link rule generation.

## Risks
- Behavior is entirely inherited from the generic include; only namespace selection happens here.

## Test/Build Signals
- `CMAKE_ASM_MASM_LINKER_INFORMATION_LOADED` being set is the main signal that the path succeeded.
