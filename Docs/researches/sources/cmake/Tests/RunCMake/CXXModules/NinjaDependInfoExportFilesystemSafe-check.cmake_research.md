# Research: sources/cmake/Tests/RunCMake/CXXModules/NinjaDependInfoExportFilesystemSafe-check.cmake

## Purpose
File facts: extension `.cmake`, 39 lines, 1959 characters, located under `sources/cmake/Tests/RunCMake/CXXModules`.
- Acts as a post-run assertion script that validates generated output against expected conditions for this case.

## Important APIs/Data Structures
- Core CMake commands observed: include, if, set, foreach, continue, endif, file, check_json, endforeach, list.
- Important variables flowing through the file: CMAKE_CURRENT_LIST_DIR, RunCMake_TEST_BINARY_DIR, CXXModules_config, actual_contents, expect_contents, CXXModules_default_build_type, RunCMake_TEST_FAILED.

## Control Flow
- The script uses `foreach` expansion to stamp out multiple near-identical cases, so behavior scales from one template rather than hand-authored repetitions.
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Includes subset-local or harness modules via "${CMAKE_CURRENT_LIST_DIR}/check-json.cmake".
- Content references other listed files, including sources/cmake/Tests/RunCMake/CXXModules/check-json.cmake, sources/cmake/Tests/RunCMake/CXXModules/expect/NinjaDependInfoExportFilesystemSafe-private.json, sources/cmake/Tests/RunCMake/CXXModules/expect/NinjaDependInfoExportFilesystemSafe-public.json, sources/cmake/Tests/RunCMake/CXXModulesCompile/check-json.cmake.
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Behavior is environment-sensitive; generator, compiler, or platform drift can change which branch executes and therefore what the expected fixture should contain.

## Test/Build Signals
- Failure is usually surfaced by appending to `RunCMake_TEST_FAILED`, making this file part of the assertion layer rather than the scenario setup layer.
