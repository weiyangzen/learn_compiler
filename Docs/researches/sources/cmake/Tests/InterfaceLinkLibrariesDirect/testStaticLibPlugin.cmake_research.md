# Research: sources/cmake/Tests/InterfaceLinkLibrariesDirect/testStaticLibPlugin.cmake

File profile: CMake helper script; 14 lines / 1021 characters.
Suite context: `InterfaceLinkLibrariesDirect`. Direct link dependency injection and ordering coverage.

## Purpose
It is a helper CMake script, registering targets such as `testStaticLibWithPlugin, testStaticLibPluginExtra, testStaticLibPlugin`; using commands including `set, add_library, target_link_libraries, set_property`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `set, add_library, target_link_libraries, set_property` Named targets/tests: `testStaticLibWithPlugin, testStaticLibPluginExtra, testStaticLibPlugin` Referenced includes/sub-build inputs: `testStaticLibPlugin PUBLIC testStaticLibWithPlugin testStaticLibPluginExtra; testStaticLibPluginExtra PUBLIC testStaticLibWithPlugin`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `testStaticLibPlugin PUBLIC testStaticLibWithPlugin testStaticLibPluginExtra; testStaticLibPluginExtra PUBLIC testStaticLibWithPlugin`.

## Integration Points
`sources/cmake/Tests/InterfaceLinkLibrariesDirect/testStaticLibPlugin.cmake` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
The suite deliberately uses poison symbols and ordering constraints, so small target-graph changes can create confusing failures.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
