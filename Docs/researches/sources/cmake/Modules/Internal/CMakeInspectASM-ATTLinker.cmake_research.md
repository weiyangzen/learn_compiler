# Research: sources/cmake/Modules/Internal/CMakeInspectASM-ATTLinker.cmake

## Purpose
This wrapper saves learned compiler/linker information for the AT&T ASM dialect by selecting the `-ATT` namespace and delegating to the generic ASM inspect module.

## Important APIs/Data Structures
- Sets `ASM_DIALECT="-ATT"`.
- Includes `Internal/CMakeInspectASMLinker`.

## Control Flow
The file sets the dialect, runs the generic inspection logic, and clears the dialect selector.

## Dependencies
- Depends on the shared ASM inspect module and already-populated `CMAKE_ASM-ATT_*` variables.

## Integration Points
- Used after linker/compiler inspection to regenerate a persistent `CMakeASM-ATTCompiler.cmake`.

## Risks
- All substantive behavior lives in the included generic module.

## Test/Build Signals
- Success produces or refreshes `CMakeASM-ATTCompiler.cmake` in `CMAKE_PLATFORM_INFO_DIR`.
