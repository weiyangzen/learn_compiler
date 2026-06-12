# Research: sources/cmake/Tests/RunCMake/CUDA_architectures/architectures-suffix.cmake

## Purpose
File facts: extension `.cmake`, 6 lines, 418 characters, located under `sources/cmake/Tests/RunCMake/CUDA_architectures`.
- Provides case-specific CMake logic for the `architectures-suffix` scenario in this RunCMake subset.

## Important APIs/Data Structures
- Core CMake commands observed: set, enable_language, message.
- Important variables flowing through the file: arch, CMAKE_CUDA_ARCHITECTURES, CMAKE_CUDA_ARCHITECTURES_ALL, CMAKE_CUDA_ARCHITECTURES_ALL_MAJOR, CMAKE_CUDA_ARCHITECTURES_NATIVE.

## Control Flow
- Control flow is straightforward and declarative: top-level commands run in file order during configure or check execution.

## Dependencies
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- The main risk is silent expectation drift if sibling fixtures evolve without corresponding updates to this scenario script.

## Test/Build Signals
- Status and error messages emitted here are part of the externally compared stdout/stderr fixtures in this subset.
