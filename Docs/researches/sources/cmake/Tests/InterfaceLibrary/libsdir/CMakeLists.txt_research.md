# Research: sources/cmake/Tests/InterfaceLibrary/libsdir/CMakeLists.txt

File profile: top-level or nested CMake project file; 28 lines / 845 characters.
Suite context: `InterfaceLibrary`. Interface library propagation, source exposure, and imported-usage coverage.

## Purpose
It is the primary test driver for the `InterfaceLibrary` case, registering targets such as `sharedlib, shareddependlib, shared_iface, imported::iface`; using commands including `include, add_library, generate_export_header, set, target_link_libraries, target_include_directories`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `include, add_library, generate_export_header, set, target_link_libraries, target_include_directories, target_compile_definitions` Named targets/tests: `sharedlib, shareddependlib, shared_iface, imported::iface` Referenced includes/sub-build inputs: `GenerateExportHeader; sharedlib PUBLIC shareddependlib; shared_iface INTERFACE sharedlib`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `GenerateExportHeader; sharedlib PUBLIC shareddependlib; shared_iface INTERFACE sharedlib`.

## Integration Points
`sources/cmake/Tests/InterfaceLibrary/libsdir/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Interface-only propagation often fails silently until a consumer target materializes the usage requirements.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
