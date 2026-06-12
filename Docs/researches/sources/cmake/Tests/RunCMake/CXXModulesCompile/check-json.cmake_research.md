# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/check-json.cmake

## Purpose
File facts: extension `.cmake`, 227 lines, 9039 characters, located under `sources/cmake/Tests/RunCMake/CXXModulesCompile`.
- Provides reusable helper logic for this subset through functions such as json_placeholders, check_json_value, check_json_array.

## Important APIs/Data Structures
- Local functions/macros: json_placeholders, check_json_value, check_json_array, check_json_object, check_json.
- Core CMake commands observed: function, string, if, else, endif, set, elseif, endfunction, return, json_placeholders.
- Important variables flowing through the file: CXXModules_config, in, config_lower, CXXModules_config_other, RunCMake_SOURCE_DIR, RunCMake_TEST_BINARY_DIR, CMAKE_CXX_OUTPUT_EXTENSION, bmiflag, bmiext, output_flag.

## Control Flow
- Defines helper functions first and then expects callers in the same directory-local subset to invoke them in scenario scripts.
- The script uses `foreach` expansion to stamp out multiple near-identical cases, so behavior scales from one template rather than hand-authored repetitions.
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Consumes harness variables exported by the RunCMake/CTest driver layer, so its semantics depend on how the surrounding test orchestration seeds those values.

## Risks
- Behavior is environment-sensitive; generator, compiler, or platform drift can change which branch executes and therefore what the expected fixture should contain.

## Test/Build Signals
- The file contributes build/test signal indirectly through configure-time success and any generated artifacts consumed by sibling checks.
