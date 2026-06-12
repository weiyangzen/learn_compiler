# Research: sources/cmake/Modules/Internal/CMakeASM_MARMASMLinkerInformation.cmake

## Purpose
This wrapper specializes the generic ASM linker-information loader for Microsoft ARM MASM dialects by selecting `_MARMASM`.

## Important APIs/Data Structures
- Temporary selector `ASM_DIALECT="_MARMASM"`.
- Delegates to `Internal/CMakeASMLinkerInformation`.

## Control Flow
The file sets the dialect selector, includes the generic ASM linker loader, and clears the selector.

## Dependencies
- Depends on the shared ASM linker-information module and matching `_MARMASM` compiler/linker variables.

## Integration Points
- Used when CMake configures ARM MASM assembler support and needs dialect-specific linker settings.

## Risks
- All substantive logic is external; this file only chooses the namespace.

## Test/Build Signals
- Indirect success signal is `CMAKE_ASM_MARMASM_LINKER_INFORMATION_LOADED`.
