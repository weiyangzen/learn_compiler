# Research: sources/cmake/Tests/RunCMake/VSSolution/SolutionItems.cmake

## Purpose
This CMake fixture defines the `SolutionItems` scenario in `VSSolution`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set_property, source_group, add_subdirectory. Notable variables/properties: DIRECTORY, APPEND, PROPERTY, VS_SOLUTION_ITEMS, CMAKE_CURRENT_LIST_DIR, FILES, REGULAR_EXPRESSION.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: solution-item-0-1.txt, solution-item-1-1.txt, solution-item-2-1.txt, solution-item-2-2.txt, SolutionItems-check-sln.cmake, SolutionItems-check-slnx.cmake, SolutionItems-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set_property, source_group, add_subdirectory Local companions: solution-item-0-1.txt, solution-item-1-1.txt, solution-item-2-1.txt, solution-item-2-2.txt, SolutionItems-check-sln.cmake, SolutionItems-check-slnx.cmake, SolutionItems-check.cmake File snapshot: set_property(DIRECTORY APPEND PROPERTY VS_SOLUTION_ITEMS solution-item-0-1.txt solution-item-1-1.txt "${CMAKE_CURRENT_LIST_DIR}/solution-item-2-1.txt" "${CMAKE_CURRENT_LIST_DIR}/solution-item-2-2.txt") source_group("Outer Group" FILES solution-item-1-1.txt) so
