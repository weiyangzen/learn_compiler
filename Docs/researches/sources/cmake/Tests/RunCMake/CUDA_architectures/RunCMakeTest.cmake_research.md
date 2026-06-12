# Research: sources/cmake/Tests/RunCMake/CUDA_architectures/RunCMakeTest.cmake

## Purpose
File facts: extension `.cmake`, 28 lines, 1120 characters, located under `sources/cmake/Tests/RunCMake/CUDA_architectures`.
- Acts as a RunCMake driver that selects test cases and dispatches configure/build/test invocations for this directory.

## Important APIs/Data Structures
- Core CMake commands observed: include, run_cmake, message, if, list, set, endif, unset, run_cmake_with_options.
- Important variables flowing through the file: RunCMake_BINARY_DIR, CMAKE_CUDA_COMPILER_ID, CMAKE_CUDA_COMPILER_VERSION, CMAKE_CUDA_ARCHITECTURES, arch, CMAKE_CUDA_FLAGS, CMAKE_MATCH_1.

## Control Flow
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Includes subset-local or harness modules via RunCMake, "${RunCMake_BINARY_DIR}/architectures-not-set-build/info.cmake" OPTIONAL.
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Behavior is environment-sensitive; generator, compiler, or platform drift can change which branch executes and therefore what the expected fixture should contain.

## Test/Build Signals
- Status and error messages emitted here are part of the externally compared stdout/stderr fixtures in this subset.
