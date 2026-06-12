# Research: sources/cmake/Tests/Java/CMakeLists.txt

File profile: top-level or nested CMake project file; 32 lines / 1243 characters.
Suite context: `Java`. Java language enablement and packaging coverage.

## Purpose
It is the primary test driver for the `Java` case, registering targets such as `Java.Jar, Java.JarSourceList, Java.JarSourceListAndOutput, Java.JarResourceNS`; using commands including `project, cmake_minimum_required, set, include, find_package, add_jar`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `project, cmake_minimum_required, set, include, find_package, add_jar, file, add_test` Named targets/tests: `Java.Jar, Java.JarSourceList, Java.JarSourceListAndOutput, Java.JarResourceNS` Referenced includes/sub-build inputs: `CTest; UseJava`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `add_test`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `CTest; UseJava`.

## Integration Points
`sources/cmake/Tests/Java/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Java support depends on host JDK tooling and generator-specific packaging behavior.

## Test/Build Signals
Build/test signals come from CMake commands `add_test`, which register the scenario or perform nested verification work.
