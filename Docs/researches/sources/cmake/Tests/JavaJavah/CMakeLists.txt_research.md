# Research: sources/cmake/Tests/JavaJavah/CMakeLists.txt

File profile: top-level or nested CMake project file; 28 lines / 731 characters.
Suite context: `JavaJavah`. Legacy javah/native-interface generation coverage.

## Purpose
It is the primary test driver for the `JavaJavah` case, registering targets such as `B, Java.Javah`; using commands including `project, cmake_minimum_required, set, include, find_package, add_jar`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `project, cmake_minimum_required, set, include, find_package, add_jar, create_javah, add_library` Named targets/tests: `B, Java.Javah` Referenced includes/sub-build inputs: `CTest; UseJava`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `add_test`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `CTest; UseJava`.

## Integration Points
`sources/cmake/Tests/JavaJavah/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Legacy tooling coverage can age badly as JDKs deprecate or replace historical native-header workflows.

## Test/Build Signals
Build/test signals come from CMake commands `add_test`, which register the scenario or perform nested verification work.
