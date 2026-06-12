# Research: sources/cmake/Tests/RunCMake/VS10Project/CustomCommandGenex.cmake

## Purpose
This CMake fixture defines the `CustomCommandGenex` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: add_custom_command, add_custom_target. Notable variables/properties: OUTPUT, COMMAND, CMAKE_COMMAND, VERBATIM, CONFIG, DEPENDS.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: CustomCommandGenex-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: add_custom_command, add_custom_target Local companions: CustomCommandGenex-check.cmake File snapshot: add_custom_command( OUTPUT "$<1:out.txt>" COMMAND ${CMAKE_COMMAND} -E touch "out.txt" VERBATIM ) add_custom_command( OUTPUT "out-$<CONFIG>.txt" COMMAND ${CMAKE_COMMAND} -E touch "out-$<CONFIG>.txt" VERBATIM ) add_custom_command( OUTPUT "out-$<CONFIG>-$<CONFIG>
