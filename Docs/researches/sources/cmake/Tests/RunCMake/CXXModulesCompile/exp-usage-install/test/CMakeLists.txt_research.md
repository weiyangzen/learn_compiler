# Research: sources/cmake/Tests/RunCMake/CXXModulesCompile/exp-usage-install/test/CMakeLists.txt

## Purpose
File facts: extension `.txt`, 67 lines, 2408 characters, located under `sources/cmake/Tests/RunCMake/CXXModulesCompile/exp-usage-install/test`.
- Provides case-specific CMake logic for the `CMakeLists` scenario in this RunCMake subset.

## Important APIs/Data Structures
- Local functions/macros: check_property.
- Core CMake commands observed: cmake_minimum_required, project, find_package, if, message, endif, function, get_property, endfunction, check_property.
- Important variables flowing through the file: property, expected, actual, export_interfaces_flag, export_usage_DIR, usage_dependent_targets.

## Control Flow
- Defines helper functions first and then expects callers in the same directory-local subset to invoke them in scenario scripts.
- The script uses `foreach` expansion to stamp out multiple near-identical cases, so behavior scales from one template rather than hand-authored repetitions.
- Branching is driven by generator, platform, or feature variables, so the same file can validate different code paths depending on the test environment.

## Dependencies
- Depends on the surrounding RunCMake/RunCTest harness to predefine cache and environment variables before evaluation.

## Integration Points
- Its integration surface is primarily the configure-time side effects it contributes to the directory-local test case.

## Risks
- The main risk is silent expectation drift if sibling fixtures evolve without corresponding updates to this scenario script.

## Test/Build Signals
- Status and error messages emitted here are part of the externally compared stdout/stderr fixtures in this subset.
