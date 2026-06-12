# Research: sources/cmake/Modules/CMakeLanguageInformation.cmake

## Purpose
This helper module provides shared logic for loading compiler-wrapper-specific platform or compiler files across language information modules. It is a small abstraction that keeps wrapper resolution consistent for Fortran, Objective-C, Objective-C++, and other languages.

## Important APIs/data structures
The only API is the macro `__cmake_include_compiler_wrapper(lang)`. It uses `CMAKE_<lang>_COMPILER_WRAPPER`, `CMAKE_<lang>_COMPILER_ID`, `CMAKE_EFFECTIVE_SYSTEM_NAME`, and the temporary result variable `_INCLUDED_WRAPPER_FILE` to search wrapper-specific include paths.

## Control flow
The macro first tries platform-specific wrapper files that include both wrapper name and compiler id, then a platform-specific wrapper file without compiler id, then compiler-specific wrapper files with and without compiler id. It stores whether an include succeeded in `_INCLUDED_WRAPPER_FILE`, giving callers a simple fallback chain without duplicating path logic.

## Dependencies
It depends on the surrounding language-information module having already populated compiler id, effective system name, and wrapper metadata. The searched files live under `Platform/` and `Compiler/` namespaces.

## Integration points
Language information modules call this helper after loading compiler and platform files so wrapper-specific behavior can refine flags or command templates. It is especially relevant for MPI-style wrappers or vendor wrapper tools that need special compile/link handling layered on top of the base compiler.

## Risks
Because the search order is implicit, multiple similarly named wrapper files can lead to nonobvious precedence. The helper also only reports success through shared variables, so callers must interpret `_INCLUDED_WRAPPER_FILE` correctly to avoid loading overly generic fallbacks afterward.

## Test/build signals
Success is indirect: wrapper-specific platform or compiler files are included and later rule variables reflect their overrides. Missing wrapper support does not error here; it simply falls through, which can lead to later build failures if wrapper-specific flags were actually required.
