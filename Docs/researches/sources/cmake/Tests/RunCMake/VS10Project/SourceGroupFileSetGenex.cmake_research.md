# Research: sources/cmake/Tests/RunCMake/VS10Project/SourceGroupFileSetGenex.cmake

## Purpose
This CMake fixture defines the `SourceGroupFileSetGenex` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: add_library, target_sources, source_group. Notable variables/properties: INTERFACE, PUBLIC, FILE_SET, HEADERS, FILES, BOOL, TRUE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: iface.h, SourceGroupFileSetGenex-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: add_library, target_sources, source_group Local companions: iface.h, SourceGroupFileSetGenex-check.cmake File snapshot: add_library(SourceGroupFileSetGenex INTERFACE) target_sources(SourceGroupFileSetGenex PUBLIC FILE_SET HEADERS FILES "$<$<BOOL:TRUE>:iface.h>") source_group("Header Files/SourceGroupFileSetGenex" FILES "$<$<BOOL:TRUE>:iface.h>")
