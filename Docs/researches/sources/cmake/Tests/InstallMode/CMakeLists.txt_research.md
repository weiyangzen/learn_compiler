# Research: sources/cmake/Tests/InstallMode/CMakeLists.txt

File profile: top-level or nested CMake project file; 124 lines / 3617 characters.
Suite context: `InstallMode`. Install-mode propagation and symlink/copy semantics coverage.

## Purpose
It is the primary test driver for the `InstallMode` case, registering targets such as `"${_name}"`; using commands including `cmake_minimum_required, project, add_subdirectory, include, add_subproject, if`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, add_subdirectory, include, add_subproject, if, enable_language, macro` Named targets/tests: `"${_name}"` Referenced includes/sub-build inputs: `Subproject.cmake; CTest; GNUInstallDirs; superpro`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if, macro, add_test`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `Subproject.cmake; CTest; GNUInstallDirs; superpro`.

## Integration Points
`sources/cmake/Tests/InstallMode/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Symlink-versus-copy assertions are platform- and filesystem-sensitive, especially on Windows and restricted CI runners.

## Test/Build Signals
Build/test signals come from CMake commands `enable_language, add_test`, which register the scenario or perform nested verification work.
