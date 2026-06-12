# Research: sources/cmake/Modules/CMakeFortranInformation.cmake

## Purpose
This module builds the default rule and flag environment for the Fortran language after compiler discovery has finished. It loads compiler- and platform-specific override files, initializes cache flags, and defines the canonical archive, compile, shared-library, and executable link commands for Fortran targets.

## Important APIs/data structures
The important variables are `CMAKE_Fortran_FLAGS[_<CONFIG>]`, `CMAKE_Fortran_STANDARD_LIBRARIES`, `CMAKE_Fortran_COMPILER_LAUNCHER`, `CMAKE_Fortran_LINKER_LAUNCHER`, `CMAKE_Fortran_CREATE_SHARED_LIBRARY`, `CMAKE_Fortran_CREATE_SHARED_MODULE`, `CMAKE_Fortran_ARCHIVE_CREATE`, `CMAKE_Fortran_ARCHIVE_APPEND`, `CMAKE_Fortran_ARCHIVE_FINISH`, `CMAKE_Fortran_COMPILE_OBJECT`, `CMAKE_Fortran_LINK_EXECUTABLE`, and the sentinel `CMAKE_Fortran_INFORMATION_LOADED`.

## Control flow
The file loads `CMakeLanguageInformation`, then includes compiler-specific files, platform-specific files keyed by compiler id or compiler basename, optional wrapper-specific overrides, and ABI files if pointer size is known. It applies user override modules, seeds initial flags from `FFLAGS`, calls `cmake_initialize_per_config_variable` to materialize per-config cache entries, imports compiler and linker launcher environment variables, applies common platform flags, defines default rule variables if platform files did not provide them, caches standard libraries, and marks Fortran as using linker information.

## Dependencies
Dependencies include `CMakeLanguageInformation`, optional `Compiler/<ID>-Fortran`, optional `Platform/<system>-<id>-Fortran` and basename-based platform files, `CMakeCommonLanguageInclude`, and any user override files. It also consumes data produced earlier by compiler detection, especially compiler id, ABI file lists, pointer size, and tool paths.

## Integration points
Generators consume the rule variables defined here to emit actual build rules for Fortran objects, libraries, and executables. The module also bridges earlier compiler detection with higher-level target creation by turning abstract compiler selection into concrete command templates.

## Risks
The fallback chain from compiler-id-specific platform files to basename-specific files can hide missing dedicated support by silently using a more generic rule set. Because many values are override-friendly, partial or stale user override files can also distort command templates in ways that only appear at build time.

## Test/build signals
Success leaves populated `CMAKE_Fortran_*` rule variables and initialized per-config flags in the cache. Problems typically surface later as malformed compile or link commands, missing default libraries, or `try_compile` behavior that differs from the main build because a referenced override file was not saved correctly.
