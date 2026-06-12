# Research: sources/cmake/Modules/Platform/Windows-NVIDIA-CUDA.cmake

## Purpose
- Adds compiler-toolchain-specific policy and command-template settings for `Windows-NVIDIA-CUDA` on top of the base platform module.

## Important APIs/Data Structures
- Primary data surface is a set of `CMAKE_*`, platform, and toolchain variables that later CMake modules consume during compiler detection and rule generation.
- Important variables touched: `CMAKE_CUDA_COMPILE_OBJECT`, `__IMPLICIT_LINKS`, `_CMAKE_VS_LINK_DLL`, `_CMAKE_VS_LINK_EXE`, `CMAKE_CUDA_CREATE_SHARED_LIBRARY`, `CMAKE_CUDA_SHARED_LIBRARY_COMPILE_DEFINITIONS`, `CMAKE_CUDA_CREATE_SHARED_MODULE`, `CMAKE_CUDA_CREATE_STATIC_LIBRARY`.

## Control Flow
- Execution is configuration-oriented: the file layers compiler-specific defaults on top of the platform baseline, using conditional branches for version quirks, ABI mode, response-file behavior, or special generators.

## Dependencies
- Listed-module dependencies: `sources/cmake/Modules/Platform/Windows-MSVC.cmake`.

## Integration Points
- This file integrates with CMake platform loading through the `Platform/<name>` naming convention. Its variables are later consumed by compiler information modules, `find_*` commands, target rule generation, and generator-specific project emitters.
- Notable state handoff variables: `CMAKE_CUDA_COMPILE_OBJECT`, `CMAKE_CUDA_COMPILER`, `CMAKE_CUDA_EXTRA_FLAGS`, `CMAKE_COMPILE_AS_CUDA_FLAG`, `CMAKE_CUDA_HOST_IMPLICIT_LINK_DIRECTORIES`, `CMAKE_CUDA_HOST_IMPLICIT_LINK_LIBRARIES`, `CMAKE_VS_LINK_DLL`, `CMAKE_VS_LINK_EXE`, `CMAKE_GENERATOR`, `CMAKE_COMMAND`, ....

## Risks
- Compiler-family modules often encode version quirks and ABI assumptions. Risks include stale response-file workarounds, incorrect linker-selection flags, and generator-specific command templates that fail only on niche toolchain/version combinations.

## Test/Build Signals
- There are no explicit tests in the file. Build-time validation is indirect: successful compiler detection, correct `find_*` behavior, and successful target link steps are the real signals that this module’s variables are coherent.
