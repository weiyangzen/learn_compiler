# Research: sources/cmake/Tests/JavaNativeHeaders/CMakeLists.txt

File profile: top-level or nested CMake project file; 31 lines / 1061 characters.
Suite context: `JavaNativeHeaders`. Native-header generation coverage for Java targets.

## Purpose
It is the primary test driver for the `JavaNativeHeaders` case, registering targets such as `D, Java.NativeHeaders, Java.ImportNativeHeaders`; using commands including `project, cmake_minimum_required, set, include, find_package, add_jar`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `project, cmake_minimum_required, set, include, find_package, add_jar, add_library, target_link_libraries` Named targets/tests: `D, Java.NativeHeaders, Java.ImportNativeHeaders` Referenced includes/sub-build inputs: `CTest; UseJava; D PRIVATE D1-native E1-native`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `add_test`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `CTest; UseJava; D PRIVATE D1-native E1-native`.

## Integration Points
`sources/cmake/Tests/JavaNativeHeaders/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Generated header names and placement are toolchain-sensitive and easy to regress across JDK versions.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries, add_test`, which register the scenario or perform nested verification work.
