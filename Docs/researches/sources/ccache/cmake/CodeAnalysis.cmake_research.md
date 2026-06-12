# Research: sources/ccache/cmake/CodeAnalysis.cmake

## Purpose
This module wires optional static-analysis tools into the CMake build by configuring compiler launcher variables for Cppcheck and Clang-Tidy.

## Important APIs/Data Structures
- Options: `ENABLE_CPPCHECK`, `ENABLE_CLANG_TIDY`.
- Variables set when enabled: `CMAKE_CXX_CPPCHECK`, `CMAKE_CXX_CLANG_TIDY`.
- Support files: `misc/cppcheck-suppressions.txt`.

## Control Flow
If `ENABLE_CPPCHECK` is on, the module searches for `cppcheck` and either configures an aggressive analysis command line or warns if unavailable. If `ENABLE_CLANG_TIDY` is on, it searches for `clang-tidy` and emits a hard configuration error if not found.

## Dependencies
It depends on the external analysis executables being installed and on the source layout matching the configured include and exclude paths.

## Integration Points
- Affects all C++ compile rules once the corresponding CMake variables are set.
- Reuses suppression data from the `misc/` directory, so documentation and tooling config stay aligned.

## Risks
Cppcheck is permissive on missing tools while Clang-Tidy is fatal, so enabling both changes failure semantics. The configured Cppcheck invocation is broad and may become noisy or slow as the codebase changes.

## Test/Build Signals
The build log itself is the signal: warnings for missing Cppcheck, fatal configure errors for missing Clang-Tidy, and emitted static-analysis diagnostics during compilation when enabled.
