# Research: sources/cmake/Tests/JavaNativeHeaders/Import/CMakeLists.txt

File profile: top-level or nested CMake project file; 19 lines / 688 characters.
Suite context: `JavaNativeHeaders`. Native-header generation coverage for Java targets.

## Purpose
It is the primary test driver for the `JavaNativeHeaders` case, using commands including `project, cmake_minimum_required, set, include, if, message`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `project, cmake_minimum_required, set, include, if, message, endif, get_property` Referenced includes/sub-build inputs: `${NATIVE_HEADERS_IMPORT_DIR}/native.cmake`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `${NATIVE_HEADERS_IMPORT_DIR}/native.cmake`.

## Integration Points
`sources/cmake/Tests/JavaNativeHeaders/Import/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Generated header names and placement are toolchain-sensitive and easy to regress across JDK versions.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
