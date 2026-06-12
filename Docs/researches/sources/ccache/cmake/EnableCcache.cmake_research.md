# Research: sources/ccache/cmake/EnableCcache.cmake

## Purpose
This small module keeps `CMAKE_C_COMPILER_LAUNCHER` and `CMAKE_CXX_COMPILER_LAUNCHER` synchronized so partial launcher configuration still enables both languages.

## Important APIs/Data Structures
- Inputs and outputs: `CMAKE_C_COMPILER_LAUNCHER`, `CMAKE_CXX_COMPILER_LAUNCHER`.
- No functions are defined; the module is pure variable reconciliation.

## Control Flow
If both launcher variables are already set, it returns immediately. Otherwise it copies the defined one into the missing one, preferring whichever launcher the caller configured explicitly.

## Dependencies
It depends only on standard CMake cache variables and does not require external packages.

## Integration Points
- Useful when users or CI set only one compiler launcher and expect ccache to wrap both C and C++ compilation.
- Complements scripts such as `misc/build-ccache-with-itself` and `misc/test-some-systems` that pass launcher flags.

## Risks
The module assumes the same launcher is valid for both languages, which is correct for ccache but would be wrong for language-specific launchers.

## Test/Build Signals
Successful use of a single configured launcher for both C and C++ compilation is the effective signal; the module itself emits no messages.
