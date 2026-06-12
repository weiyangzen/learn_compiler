# Research: sources/cmake/Tests/RunCMake/MultiLint/setup_skip_linter_test.cmake

## Purpose
This CMake script defines reusable test logic around `setup_skip_linter_test` and drives a targeted `MultiLint` scenario through CMake commands such as `include_guard, function, if, set`.

## Important APIs/Data Structures
Defined macros/functions: `setup_skip_linter_test`. Primary CMake commands: `include_guard, function, if, set, endif, string, add_executable, target_sources`. Key variables referenced: `lang, maybe_genex_pre, PSEUDO_IWYU, maybe_genex_post, PSEUDO_TIDY, PSEUDO_CPPLINT, PSEUDO_CPPCHECK, ext, prop_fs, prop_sf`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `include_guard` and continues through `function, if, set, endif, string` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MultiLint` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `include_guard, function, if, set, endif, string`. File snapshot: include_guard() function(setup_skip_linter_test lang) if(lang STREQUAL "CXX")
