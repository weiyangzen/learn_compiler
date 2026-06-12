# Research: sources/cmake/Modules/CMakeDetermineCUDACompiler.cmake

## Purpose
This module performs full CUDA compiler and toolkit discovery. It validates generator support, finds `nvcc` or Clang CUDA frontends, resolves the host compiler, finds toolkit roots and tools, determines compiler id, parses implicit link information, derives default architectures, and persists the resulting CUDA toolchain state.

## Important APIs/Data Structures
- Includes `CMakeDetermineCompiler.cmake` and `CMakeParseImplicitLinkInfo.cmake`.
- Inputs include `CUDACXX`, `CUDAHOSTCXX`, `CUDAARCHS`, `CMAKE_CUDA_HOST_COMPILER`, and `CMAKE_CUDA_COMPILER_TARGET`.
- Uses internal helpers like `Internal/CMakeCUDAFindToolkit`, `Internal/CMakeCUDAArchitecturesValidate`, `Internal/CMakeCUDAArchitecturesAll`, `Internal/CMakeNVCCParseImplicitInfo`, and `Internal/CMakeCUDAFilterImplicitLibs`.
- Persists to `CMakeCUDACompiler.cmake`.

## Control Flow
- Rejects unsupported generators up front.
- For non-Visual-Studio generators, resolves the CUDA compiler from environment or default `nvcc`, then normalizes/validates the host compiler.
- Runs a first-pass vendor probe to distinguish NVIDIA vs Clang, finds the toolkit, chooses compiler-id test flags, validates user-supplied architectures, and reruns compiler identification to gather full produced output.
- After identification it fills toolkit/version state, computes all supported architectures, parses implicit link information, filters libraries, sets default architectures if none were configured, and persists the result.

## Dependencies
- Depends on multiple internal CUDA helper modules plus generic compiler-detection support.
- Relies on CUDA toolkit file layout and sometimes real hardware/toolkit target directories.

## Integration Points
- Central path for `enable_language(CUDA)`.
- Produces host-link, include-directory, architecture-default, and toolkit-root variables later consumed by `CMakeCUDAInformation.cmake` and `FindCUDAToolkit`.

## Risks
- One of the most environment-sensitive modules in the set: generator constraints, toolkit layout, host compiler coordination, cross-compiling logic, and default architecture inference all interact.
- NVIDIA and Clang flows are materially different and rely on fragile output parsing and path heuristics.
- Failure to infer a default architecture becomes a fatal error when policy logic requires it.

## Test/Build Signals
- Hard failures for unsupported generators, invalid host/compiler paths, missing toolkit pieces, impossible target-directory inference, or failed default-architecture detection.
- Positive signals include populated toolkit/version variables, parsed implicit link info, and a configured `CMakeCUDACompiler.cmake`.
