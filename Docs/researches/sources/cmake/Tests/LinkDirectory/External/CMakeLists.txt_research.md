# Research: sources/cmake/Tests/LinkDirectory/External/CMakeLists.txt

File profile: top-level or nested CMake project file; 28 lines / 991 characters.
Suite context: `LinkDirectory`. Link directory propagation and external sub-build coverage.

## Purpose
It is the primary test driver for the `LinkDirectory` case, registering targets such as `myexe2, myexe3, myexe, mylibs`; using commands including `cmake_minimum_required, project, set, get_property, if, endif`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, set, get_property, if, endif, add_executable, set_property` Named targets/tests: `myexe2, myexe3, myexe, mylibs` Referenced includes/sub-build inputs: `myexe2 PRIVATE mylibA mylibB; mylibs INTERFACE mylibA mylibB; myexe3 PRIVATE mylibs; myexe mylibA mylibB`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `myexe2 PRIVATE mylibA mylibB; mylibs INTERFACE mylibA mylibB; myexe3 PRIVATE mylibs; myexe mylibA mylibB`.

## Integration Points
`sources/cmake/Tests/LinkDirectory/External/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Link-directory ordering often depends on linker semantics that differ across platforms.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
