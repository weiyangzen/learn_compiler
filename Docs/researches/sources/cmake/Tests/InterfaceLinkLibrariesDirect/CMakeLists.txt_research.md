# Research: sources/cmake/Tests/InterfaceLinkLibrariesDirect/CMakeLists.txt

File profile: top-level or nested CMake project file; 161 lines / 8057 characters.
Suite context: `InterfaceLinkLibrariesDirect`. Direct link dependency injection and ordering coverage.

## Purpose
It is the primary test driver for the `InterfaceLinkLibrariesDirect` case, registering targets such as `InterfaceLinkLibrariesDirect, UseSharedLibWithHelper, exe_use_static_A_public, exe_use_static_A_private, exe_use_static_A_public_explicit`; using commands including `cmake_minimum_required, project, include, add_executable, target_link_libraries, add_library`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, include, add_executable, target_link_libraries, add_library, target_compile_definitions, set_property` Named targets/tests: `InterfaceLinkLibrariesDirect, UseSharedLibWithHelper, exe_use_static_A_public, exe_use_static_A_private, exe_use_static_A_public_explicit, order_main, force_main, ExePlugin` Referenced includes/sub-build inputs: `testStaticLibPlugin.cmake; testSharedLibWithHelper.cmake; testExeWithPluginHelper.cmake; InterfaceLinkLibrariesDirect PRIVATE testStaticLibWithPlugin; UseSharedLibWithHelper PRIVATE testSharedLibWithHelper testSharedLibHelperExclude; ExePlugin PRIVATE testExeWithPluginHelper testExePluginHelperExclude`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `testStaticLibPlugin.cmake; testSharedLibWithHelper.cmake; testExeWithPluginHelper.cmake; InterfaceLinkLibrariesDirect PRIVATE testStaticLibWithPlugin; UseSharedLibWithHelper PRIVATE testSharedLibWithHelper testSharedLibHelperExclude; ExePlugin PRIVATE testExeWithPluginHelper testExePluginHelperExclude; static_A_public PUBLIC A; static_A_private PRIVATE A`.

## Integration Points
`sources/cmake/Tests/InterfaceLinkLibrariesDirect/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
The suite deliberately uses poison symbols and ordering constraints, so small target-graph changes can create confusing failures.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
