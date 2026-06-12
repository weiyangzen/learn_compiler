# Research: sources/cmake/Tests/MSManifest/Subdir2/CMakeLists.txt

File profile: top-level or nested CMake project file; 23 lines / 1201 characters.
Suite context: `MSManifest`. Windows manifest embedding and merge behavior coverage.

## Purpose
It is the primary test driver for the `MSManifest` case, registering targets such as `MSMultipleManifest, MSMultipleManifestNonIncremental, MSManifest.Multiple, MSManifest.Multiple.NonIncremental`; using commands including `configure_file, add_executable, if, add_test, set_property, endif`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `configure_file, add_executable, if, add_test, set_property, endif` Named targets/tests: `MSMultipleManifest, MSMultipleManifestNonIncremental, MSManifest.Multiple, MSManifest.Multiple.NonIncremental` Referenced includes/sub-build inputs: `test_manifest1.in; test_manifest2.in; test_manifest3.in`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if, add_test`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `test_manifest1.in; test_manifest2.in; test_manifest3.in`.

## Integration Points
`sources/cmake/Tests/MSManifest/Subdir2/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Manifest merge behavior is highly toolchain-specific and can be hard to diagnose from CTest failures alone.

## Test/Build Signals
Build/test signals come from CMake commands `configure_file, add_test`, which register the scenario or perform nested verification work.
