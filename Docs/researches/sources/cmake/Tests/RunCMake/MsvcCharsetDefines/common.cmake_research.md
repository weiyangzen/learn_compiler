# Research: sources/cmake/Tests/RunCMake/MsvcCharsetDefines/common.cmake

## Purpose
This CMake script defines reusable test logic around `msvcCharsetDefs_addTests` and drives a targeted `MsvcCharsetDefines` scenario through CMake commands such as `enable_language, function, block, if`.

## Important APIs/Data Structures
Defined macros/functions: `msvcCharsetDefs_addTests`. Primary CMake commands: `enable_language, function, block, if, cmake_policy, endif, set, add_executable`. Key variables referenced: `language, policy_value, suffix, extension, expected_define, passed_define`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `function, block, if, cmake_policy, endif` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `MsvcCharsetDefines` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, function, block, if, cmake_policy, endif`. File snapshot: enable_language(${language}) function(msvcCharsetDefs_addTests policy_value suffix expected_define passed_define) block(SCOPE_FOR POLICIES)
