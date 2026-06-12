# Research: sources/cmake/Tests/RunCMake/CXXModules/RunCMakeTest.cmake

## Purpose
File facts: extension `.cmake`, 138 lines, 4166 characters, located under `sources/cmake/Tests/RunCMake/CXXModules`.
- Acts as a RunCMake driver that selects test cases and dispatches configure/build/test invocations for this directory.

## Important APIs/Data Structures
- Core CMake commands observed: include, set, if, list, endif, run_cmake, run_cmake_with_options, execute_process, message, return.
- Important variables flowing through the file: CMake_TEST_CXX_STDLIB_MODULES_JSON, stdlib_custom_json, RunCMake_BINARY_DIR, CMAKE_CXX20_STANDARD_COMPILE_OPTION, CMAKE_MAKE_PROGRAM, err, fileset_type, scope, target_type, RunCMake_GENERATOR.

## Control Flow
- The script uses `foreach` expansion to stamp out multiple near-identical cases, so behavior scales from one template rather than hand-authored repetitions.
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Includes subset-local or harness modules via RunCMake, "${RunCMake_BINARY_DIR}/Inspect-build/info.cmake".
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Behavior is environment-sensitive; generator, compiler, or platform drift can change which branch executes and therefore what the expected fixture should contain.
- The file shells out to external build/test tools, which increases sensitivity to tool availability, exit codes, and filesystem state.

## Test/Build Signals
- Status and error messages emitted here are part of the externally compared stdout/stderr fixtures in this subset.
