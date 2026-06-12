# Research: sources/cmake/Modules/Platform/Linker/Windows-LLD.cmake

## Purpose
- Defines shared linker-family behavior for `Windows-LLD` by exporting a macro/function that stamps platform linker identity and related link-processing capabilities for downstream language-specific wrappers.

## Important APIs/Data Structures
- Defined macros/functions: `macro(__windows_linker_lld)`.
- Important variables touched: `CMAKE_${lang}_PLATFORM_LINKER_ID`, `CMAKE_${lang}_LINK_LIBRARIES_PROCESSING`.

## Control Flow
- Execution first guards against repeated inclusion when applicable, then defines shared setup macro(s) `__windows_linker_lld`. These macros are inert until a language-specific wrapper or platform module invokes them, at which point they stamp linker IDs and optional link-processing features into `CMAKE_<LANG>_*` variables.

## Dependencies
- Listed-module dependencies: `sources/cmake/Modules/Platform/Linker/Windows-GNU.cmake`, `sources/cmake/Modules/Platform/Linker/Windows-MSVC.cmake`.

## Integration Points
- Integration happens inside CMake’s platform-selection pipeline: the file is chosen by naming convention from platform, compiler, linker, and language IDs, and it ultimately influences `CMAKE_<LANG>_*` link rule variables consumed by generator backends.

## Risks
- These macros mutate global `CMAKE_<LANG>_*` link variables, so an incorrect linker ID, stale cached capability probe, or version-specific flag mismatch can cascade into all targets for that language on the platform.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
