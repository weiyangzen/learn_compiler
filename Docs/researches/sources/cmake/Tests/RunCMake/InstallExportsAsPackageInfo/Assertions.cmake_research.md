# Research: sources/cmake/Tests/RunCMake/InstallExportsAsPackageInfo/Assertions.cmake

## Purpose
This CMake script defines reusable test logic around `expect_value, expect_array, expect_object` and drives a targeted `InstallExportsAsPackageInfo` scenario through CMake commands such as `macro, if, list, set`.

## Important APIs/Data Structures
Defined macros/functions: `expect_value, expect_array, expect_object, expect_null, expect_missing, _expect`. Primary CMake commands: `macro, if, list, set, return, endif, endmacro, function`. Key variables referenced: `actual, op, expected, name, entity, content, ARGN, actual_value, expected_value, actual_type`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `macro` and continues through `if, list, set, return, endif` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallExportsAsPackageInfo` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `macro, if, list, set, return, endif`. File snapshot: macro(_expect entity op actual expected) if(NOT "${actual}" ${op} "${expected}") list(JOIN ARGN "." name)
