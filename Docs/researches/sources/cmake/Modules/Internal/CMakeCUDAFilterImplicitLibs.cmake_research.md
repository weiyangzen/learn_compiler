# Research: sources/cmake/Modules/Internal/CMakeCUDAFilterImplicitLibs.cmake

## Purpose
This macro removes CUDA runtime libraries and a few host-side transitive dependencies from the list of implicit libraries that CMake would otherwise pass to the host linker unconditionally.

## Important APIs/Data Structures
- Entry point: `cmake_cuda_filter_implicit_libs(_var_CMAKE_CUDA_IMPLICIT_LINK_LIBRARIES)`.
- Removes `cudart`, `cudart_static`, `cudadevrt`, and Linux static-runtime dependencies `rt`, `pthread`, `dl`.

## Control Flow
The macro performs a single `list(REMOVE_ITEM ...)` mutation on the caller-provided variable name, relying on macro scope to edit it in place.

## Dependencies
- Assumes earlier CUDA compiler parsing populated a list of implicit link libraries.
- Encodes policy that CUDA runtime selection is controlled elsewhere by `CMAKE_CUDA_RUNTIME_LIBRARY`.

## Integration Points
- Used after implicit-link parsing so CMake does not duplicate runtime libraries that are handled explicitly by higher-level CUDA runtime logic.

## Risks
- The removed dependency list is policy-heavy and host-specific; changes in CUDA packaging could require updates.
- Since this is a macro, it mutates caller state directly.

## Test/Build Signals
- After invocation, the caller’s implicit library list should no longer contain the filtered runtime entries.
