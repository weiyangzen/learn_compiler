# Research: sources/cmake/Tests/LinkStatic/CMakeLists.txt

File profile: top-level or nested CMake project file; 30 lines / 1114 characters.
Suite context: `LinkStatic`. Static-link preference and output mode coverage.

## Purpose
It is the primary test driver for the `LinkStatic` case, registering targets such as `LinkStatic`; using commands including `cmake_minimum_required, if, cmake_policy, endif, project, message`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, if, cmake_policy, endif, project, message, find_library, get_filename_component` Named targets/tests: `LinkStatic` Referenced includes/sub-build inputs: `LinkStatic ${MATH_LIBRARIES}`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `LinkStatic ${MATH_LIBRARIES}`.

## Integration Points
`sources/cmake/Tests/LinkStatic/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Static-link preferences can be obscured by platform defaults and cache state.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
