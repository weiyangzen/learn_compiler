# Research: sources/cmake/Tests/InstallMode/subpro_c_nested_lib/subsubpro_c2_lib/CMakeLists.txt

File profile: top-level or nested CMake project file; 71 lines / 1666 characters.
Suite context: `InstallMode`. Install-mode propagation and symlink/copy semantics coverage.

## Purpose
It is the primary test driver for the `InstallMode` case, registering targets such as `the_c2_lib`; using commands including `cmake_minimum_required, project, find_package, include, add_library, target_link_libraries`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, find_package, include, add_library, target_link_libraries, set_property, target_include_directories` Named targets/tests: `the_c2_lib` Referenced includes/sub-build inputs: `GNUInstallDirs; CMakePackageConfigHelpers; the_c2_lib PUBLIC the_c1_lib`

## Control Flow
The file is declarative rather than imperative; CMake evaluates commands in source order and conditionals or loops, when present, gate which targets and checks are registered.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `GNUInstallDirs; CMakePackageConfigHelpers; the_c2_lib PUBLIC the_c1_lib`.

## Integration Points
`sources/cmake/Tests/InstallMode/subpro_c_nested_lib/subsubpro_c2_lib/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Symlink-versus-copy assertions are platform- and filesystem-sensitive, especially on Windows and restricted CI runners.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
