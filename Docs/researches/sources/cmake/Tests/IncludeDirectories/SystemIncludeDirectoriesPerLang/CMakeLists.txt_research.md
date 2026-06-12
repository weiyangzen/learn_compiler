# Research: sources/cmake/Tests/IncludeDirectories/SystemIncludeDirectoriesPerLang/CMakeLists.txt

File profile: top-level or nested CMake project file; 23 lines / 1337 characters.
Suite context: `IncludeDirectories`. Include-directory propagation, ordering, and system-include behavior coverage.

## Purpose
It is the primary test driver for the `IncludeDirectories` case, registering targets such as `consume_multi_lang_includes, c_interface, cxx_interface`; using commands including `cmake_minimum_required, project, add_library, set_target_properties, target_compile_options, add_executable`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, add_library, set_target_properties, target_compile_options, add_executable, target_link_libraries` Named targets/tests: `consume_multi_lang_includes, c_interface, cxx_interface` Referenced includes/sub-build inputs: `consume_multi_lang_includes PRIVATE c_interface cxx_interface`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `consume_multi_lang_includes PRIVATE c_interface cxx_interface`.

## Integration Points
`sources/cmake/Tests/IncludeDirectories/SystemIncludeDirectoriesPerLang/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Ordering-sensitive checks can produce platform-specific behavior, especially when compilers normalize system includes differently.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
