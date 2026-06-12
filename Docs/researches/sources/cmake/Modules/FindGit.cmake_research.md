# Research: sources/cmake/Modules/FindGit.cmake

## Purpose
`FindGit.cmake` locates the Git executable, caches its version for the duration of a CMake run, and optionally exposes it as an imported executable target for generator-expression-safe use in project mode.

## Important APIs/Data Structures
Public outputs are `Git_FOUND`, `Git_VERSION`, `GIT_EXECUTABLE`, and deprecated aliases `GIT_FOUND` / `GIT_VERSION_STRING`. The imported target is `Git::Git`. An internal global property `_CMAKE_FindGit_GIT_EXECUTABLE_VERSION` memoizes the executable/version pair to avoid repeated `git --version` calls.

## Control Flow
The module builds a candidate executable-name list, with Windows-specific preference for `git.cmd`, GitHub PortableGit, and SourceTree layouts. It performs a normal `find_program`, then an additional Windows-only search under `Git/` subdirectories without inheriting PATH. If an executable is found, it reuses the memoized version when possible; otherwise it runs `git --version`, parses the output, stores the result in the global property, and in project role creates `Git::Git`. Final validation is done through `find_package_handle_standard_args`.

## Dependencies
The module depends only on standard CMake primitives and `FindPackageHandleStandardArgs`. Platform-specific behavior depends on Windows environment layout and CMake's global `CMAKE_ROLE` property.

## Integration Points
Projects use `find_package(Git)` for build metadata extraction, source stamping, or custom commands that invoke Git. `Git::Git` is the target-form integration point for target-aware command composition.

## Risks
The version cache is intentionally per-run only; that is correct for performance, but it means path changes during a configure pass are not reevaluated unless the executable path also changes. Windows heuristics may select an unexpected Git installation when multiple clients are installed.

## Test/Build Signals
Healthy signals are a resolved `GIT_EXECUTABLE`, a parsed `Git_VERSION`, and `Git::Git` creation when `CMAKE_ROLE` is `PROJECT`. Common failure signals are missing Git in PATH or Windows-specific stubs that do not behave like a general Git client.
