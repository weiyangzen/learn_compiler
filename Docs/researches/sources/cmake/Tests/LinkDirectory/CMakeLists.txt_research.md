# Research: sources/cmake/Tests/LinkDirectory/CMakeLists.txt

File profile: top-level or nested CMake project file; 45 lines / 1819 characters.
Suite context: `LinkDirectory`. Link directory propagation and external sub-build coverage.

## Purpose
It is the primary test driver for the `LinkDirectory` case, registering targets such as `mylibA, mylibB`; using commands including `cmake_minimum_required, project, if, file, endif, add_library`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, if, file, endif, add_library, set_property, include` Named targets/tests: `mylibA, mylibB` Referenced includes/sub-build inputs: `ExternalProject; External/ DESTINATION External PATTERN CVS EXCLUDE`

## Control Flow
The file is declarative rather than imperative; CMake evaluates commands in source order and conditionals or loops, when present, gate which targets and checks are registered.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `ExternalProject; External/ DESTINATION External PATTERN CVS EXCLUDE`.

## Integration Points
`sources/cmake/Tests/LinkDirectory/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Link-directory ordering often depends on linker semantics that differ across platforms.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
