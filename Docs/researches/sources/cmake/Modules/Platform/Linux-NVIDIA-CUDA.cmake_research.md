# Research: sources/cmake/Modules/Platform/Linux-NVIDIA-CUDA.cmake

## Purpose
- Adds compiler-toolchain-specific policy and command-template settings for `Linux-NVIDIA-CUDA` on top of the base platform module.

## Important APIs/Data Structures
- Primary data surface is a set of `CMAKE_*`, platform, and toolchain variables that later CMake modules consume during compiler detection and rule generation.
- Important variables touched: `CMAKE_CUDA_VERBOSE_LINK_FLAG`, `CMAKE_CUDA_USING_LINKER_SYSTEM`, `CMAKE_CUDA_USING_LINKER_LLD`, `CMAKE_CUDA_USING_LINKER_BFD`, `CMAKE_CUDA_USING_LINKER_GOLD`, `CMAKE_CUDA_USING_LINKER_MOLD`.

## Control Flow
- Execution is configuration-oriented: the file layers compiler-specific defaults on top of the platform baseline, using conditional branches for version quirks, ABI mode, response-file behavior, or special generators.

## Dependencies
- No `include(...)` calls appear here; the module relies on variables and macros already present in the CMake run.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_CUDA_VERBOSE_LINK_FLAG`, `CMAKE_CUDA_USING_LINKER_SYSTEM`, `CMAKE_CUDA_USING_LINKER_LLD`, `CMAKE_CUDA_USING_LINKER_BFD`, `CMAKE_CUDA_USING_LINKER_GOLD`, `CMAKE_CUDA_USING_LINKER_MOLD`.

## Risks
- Compiler-family modules often encode version quirks and ABI assumptions. Risks include stale response-file workarounds, incorrect linker-selection flags, and generator-specific command templates that fail only on niche toolchain/version combinations.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
