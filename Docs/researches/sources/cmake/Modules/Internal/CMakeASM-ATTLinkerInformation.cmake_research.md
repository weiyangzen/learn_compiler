# Research: sources/cmake/Modules/Internal/CMakeASM-ATTLinkerInformation.cmake

## Purpose
This wrapper selects the `-ATT` assembler dialect and delegates linker-information loading to the generic ASM linker-information module.

## Important APIs/Data Structures
- Sets transient `ASM_DIALECT` to `-ATT`.
- Includes `Internal/CMakeASMLinkerInformation`.
- Clears `ASM_DIALECT` afterward.

## Control Flow
The file is linear: set dialect, include the generic implementation, then unset the temporary selector so it does not leak into later includes.

## Dependencies
- Depends on `Internal/CMakeASMLinkerInformation` and on previously discovered `CMAKE_ASM-ATT_*` variables used there.

## Integration Points
- Participates in CMake’s linker-configuration path for AT&T-syntax assembly sources.
- The include target resolves platform/linker modules based on `ASM_DIALECT`.

## Risks
- The file itself is thin; almost all behavior comes from the shared implementation.
- Incorrect dialect naming would redirect includes to the wrong variable namespace.

## Test/Build Signals
- Success is indirect: `CMAKE_ASM-ATT_LINKER_INFORMATION_LOADED` should become true through the included module.
- Misconfiguration would show up as missing linker settings or failed optional includes downstream.
