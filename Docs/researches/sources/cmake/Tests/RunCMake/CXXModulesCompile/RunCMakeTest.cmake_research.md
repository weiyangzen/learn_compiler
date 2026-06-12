# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/RunCMakeTest.cmake

## Purpose
File facts: extension `.cmake`, 390 lines, 15813 characters, located under `sources/cmake/Tests/RunCMake/CXXModulesCompile`.
- Acts as a RunCMake driver that selects test cases and dispatches configure/build/test invocations for this directory.

## Important APIs/Data Structures
- Local functions/macros: run_cxx_module_test, run_cxx_module_test_target, run_cxx_module_test_rebuild, run_cxx_module_import_test, run_cxx_module_test_ninja.
- Core CMake commands observed: include, set, if, list, endif, run_cmake, execute_process, message, return, string.
- Important variables flowing through the file: CMake_TEST_CXX_STDLIB_MODULES_JSON, stdlib_custom_json, RunCMake_BINARY_DIR, CMAKE_MAKE_PROGRAM, err, CMake_TEST_MODULE_COMPILATION, directory, CMAKE_CURRENT_LIST_DIR, test_name, prefix.

## Control Flow
- Defines helper functions first and then expects callers in the same directory-local subset to invoke them in scenario scripts.
- The script uses `foreach` expansion to stamp out multiple near-identical cases, so behavior scales from one template rather than hand-authored repetitions.
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Includes subset-local or harness modules via RunCMake, "${RunCMake_BINARY_DIR}/Inspect-build/info.cmake", "${RunCMake_TEST_SOURCE_DIR}/pre-rebuild.cmake".
- Content references other listed files, including sources/cmake/Tests/RunCMake/CXXModulesCompile/deep-chain/d.cxx, sources/cmake/Tests/RunCMake/CXXModulesCompile/depchain-collation-restat/pre-rebuild.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/depchain-modmap/pre-rebuild.cmake, sources/cmake/Tests/RunCMake/CXXModulesCompile/depchain-mods-json-file/pre-rebuild.cmake.
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Behavior is environment-sensitive; generator, compiler, or platform drift can change which branch executes and therefore what the expected fixture should contain.
- The file shells out to external build/test tools, which increases sensitivity to tool availability, exit codes, and filesystem state.

## Test/Build Signals
- Status and error messages emitted here are part of the externally compared stdout/stderr fixtures in this subset.
