# Research: sources/cmake/Tests/RunCMake/VS10Project/CustomCommandParallel.cmake

## Purpose
This CMake fixture defines the `CustomCommandParallel` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: cmake_policy, add_custom_command, add_custom_target. Notable variables/properties: VERSION, CMP0147, OUTPUT, COMMAND, SET, NEW, DEPENDS.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: CustomCommandParallel-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: cmake_policy, add_custom_command, add_custom_target Local companions: CustomCommandParallel-check.cmake File snapshot: cmake_policy(VERSION 3.26) # CMP0147 left unset add_custom_command(OUTPUT "cmp0147-old.txt" COMMAND echo) cmake_policy(SET CMP0147 NEW) add_custom_command(OUTPUT "cmp0147-new.txt" COMMAND echo) add_custom_target(foo DEPENDS "cmp0147-old.txt" "cmp0147-new.txt")
