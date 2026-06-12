# Research: sources/cmake/Modules/Internal/CMakeASM_NASMLinkerInformation.cmake

## Purpose
This wrapper selects the `_NASM` dialect and reuses the generic ASM linker-information module for NASM toolchains.

## Important APIs/Data Structures
- Transient `ASM_DIALECT="_NASM"`.
- Include boundary at `Internal/CMakeASMLinkerInformation`.

## Control Flow
The file sets the dialect, includes the shared implementation, and then clears the dialect variable.

## Dependencies
- Requires the shared ASM linker loader and earlier NASM compiler/linker detection.

## Integration Points
- Used when CMake prepares NASM linker metadata and platform linker flags.

## Risks
- Thin wrapper; misbehavior almost always comes from the shared implementation or missing platform files.

## Test/Build Signals
- Success is reflected through `CMAKE_ASM_NASM_LINKER_INFORMATION_LOADED`.
