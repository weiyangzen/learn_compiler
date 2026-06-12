# Research: sources/cmake/Modules/Platform/Linker/Windows-MSVC.cmake

## Purpose
- Defines shared linker-family behavior for `Windows-MSVC` by exporting a macro/function that stamps platform linker identity and related link-processing capabilities for downstream language-specific wrappers.

## Important APIs/Data Structures
- Defined macros/functions: `macro(__windows_linker_msvc)`.
- Important variables touched: `CMAKE_LINK_LIBRARY_USING_WHOLE_ARCHIVE`, `CMAKE_LINK_LIBRARY_USING_WHOLE_ARCHIVE_SUPPORTED`, `CMAKE_LINK_LIBRARY_WHOLE_ARCHIVE_ATTRIBUTES`, `CMAKE_${lang}_PLATFORM_LINKER_ID`, `CMAKE_${lang}_LINK_LIBRARIES_PROCESSING`, `CMAKE_${lang}_LINK_LIBRARY_USING_WHOLE_ARCHIVE`, `CMAKE_${lang}_LINK_LIBRARY_USING_WHOLE_ARCHIVE_SUPPORTED`, `CMAKE_${lang}_LINK_LIBRARY_WHOLE_ARCHIVE_ATTRIBUTES`.

## Control Flow
- Execution first guards against repeated inclusion when applicable, then defines shared setup macro(s) `__windows_linker_msvc`. These macros are inert until a language-specific wrapper or platform module invokes them, at which point they stamp linker IDs and optional link-processing features into `CMAKE_<LANG>_*` variables.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- Integration happens inside CMake’s platform-selection pipeline: the file is chosen by naming convention from platform, compiler, linker, and language IDs, and it ultimately influences `CMAKE_<LANG>_*` link rule variables consumed by generator backends.
- Notable state handoff variables: `MSVC_VERSION`, `CMAKE_LINK_LIBRARY_USING_WHOLE_ARCHIVE`, `CMAKE_LINK_LIBRARY_USING_WHOLE_ARCHIVE_SUPPORTED`, `CMAKE_LINK_LIBRARY_WHOLE_ARCHIVE_ATTRIBUTES`.

## Risks
- These macros mutate global `CMAKE_<LANG>_*` link variables, so an incorrect linker ID, stale cached capability probe, or version-specific flag mismatch can cascade into all targets for that language on the platform.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
