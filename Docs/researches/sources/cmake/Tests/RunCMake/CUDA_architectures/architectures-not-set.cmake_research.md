# Research: sources/cmake/Tests/RunCMake/CUDA_architectures/architectures-not-set.cmake

## Purpose
File facts: extension `.cmake`, 7 lines, 299 characters, located under `sources/cmake/Tests/RunCMake/CUDA_architectures`.
- Provides case-specific CMake logic for the `architectures-not-set` scenario in this RunCMake subset.

## Important APIs/Data Structures
- Core CMake commands observed: unset, enable_language, file, set.
- Important variables flowing through the file: CMAKE_CURRENT_BINARY_DIR, CMAKE_CUDA_COMPILER_ID, CMAKE_CUDA_COMPILER_VERSION, CMAKE_CUDA_ARCHITECTURES.

## Control Flow
- Control flow is straightforward and declarative: top-level commands run in file order during configure or check execution.

## Dependencies
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Behavior is environment-sensitive; generator, compiler, or platform drift can change which branch executes and therefore what the expected fixture should contain.

## Test/Build Signals
- The file contributes build/test signal indirectly through configure-time success and any generated artifacts consumed by sibling checks.
