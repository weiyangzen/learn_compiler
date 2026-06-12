# Research: sources/cmake/Modules/Platform/Linux-LCC-Fortran.cmake

## Purpose
- Adds compiler-toolchain-specific policy and command-template settings for `Linux-LCC-Fortran` on top of the base platform module.

## Important APIs/Data Structures
- Primary data surface is a set of `CMAKE_*`, platform, and toolchain variables that later CMake modules consume during compiler detection and rule generation.
- Important variables touched: `CMAKE_SHARED_LIBRARY_LINK_Fortran_FLAGS`.

## Control Flow
- Execution is configuration-oriented: the file layers compiler-specific defaults on top of the platform baseline, using conditional branches for version quirks, ABI mode, response-file behavior, or special generators.

## Dependencies
- Listed-module dependencies: `sources/cmake/Modules/Platform/Linux-LCC.cmake`.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_Fortran_COMPILER_VERSION`, `CMAKE_SHARED_LIBRARY_LINK_Fortran_FLAGS`, `CMAKE_Fortran_CREATE_PREPROCESSED_SOURCE`.

## Risks
- Compiler-family modules often encode version quirks and ABI assumptions. Risks include stale response-file workarounds, incorrect linker-selection flags, and generator-specific command templates that fail only on niche toolchain/version combinations.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
