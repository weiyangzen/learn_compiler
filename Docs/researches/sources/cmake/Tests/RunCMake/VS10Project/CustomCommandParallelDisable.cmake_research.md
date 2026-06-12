# Research: sources/cmake/Tests/RunCMake/VS10Project/CustomCommandParallelDisable.cmake

## Purpose
This CMake fixture defines the `CustomCommandParallelDisable` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: block, cmake_policy, add_custom_command, set_property, add_custom_target, endblock. Notable variables/properties: SET, CMP0147, NEW, OUTPUT, COMMAND, MAIN_DEPENDENCY, SOURCE, PROPERTY.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: bar.cpp, bar.txt, foo.cpp, foo.txt, CustomCommandParallelDisable-check.cmake, CustomCommandParallelDisable-stderr.txt Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: block, cmake_policy, add_custom_command, set_property, add_custom_target, endblock Local companions: bar.cpp, bar.txt, foo.cpp, foo.txt, CustomCommandParallelDisable-check.cmake, CustomCommandParallelDisable-stderr.txt File snapshot: block() cmake_policy(SET CMP0147 NEW) # Build custom commands in parallel by default add_custom_command(OUTPUT "foo.out.txt" COMMAND echo Foo > foo.out.txt MAIN_DEPENDENCY "foo.txt") add_custom_command(OUTPUT "bar.out.txt" COMMAND echo Bar > bar.out.txt MAIN_D
