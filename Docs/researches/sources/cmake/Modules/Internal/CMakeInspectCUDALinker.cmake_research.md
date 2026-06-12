# Research: sources/cmake/Modules/Internal/CMakeInspectCUDALinker.cmake

## Purpose
This module persists the learned CUDA compiler/linker configuration into the platform-info directory.

## Important APIs/Data Structures
- Expands `${CMAKE_ROOT}/Modules/CMakeCUDACompiler.cmake.in` into `${CMAKE_PLATFORM_INFO_DIR}/CMakeCUDACompiler.cmake`.

## Control Flow
The file performs a single `configure_file` call using existing CUDA compiler/linker variables.

## Dependencies
- Depends on earlier CUDA detection and on the `CMakeCUDACompiler.cmake.in` template.

## Integration Points
- Saves CUDA configuration for future configure passes.

## Risks
- No local validation of required template variables.

## Test/Build Signals
- Success creates or refreshes `CMakeCUDACompiler.cmake`.
