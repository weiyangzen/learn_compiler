# Research: sources/cmake/Tests/GhsMulti/GhsMultiIntegrity/GhsMultiIntegrityDDInt/Int/CMakeLists.txt

File profile: top-level or nested CMake project file; 1 lines / 32 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is the primary test driver for the `GhsMulti` case, registering targets such as `AppDD`; using commands including `add_executable`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `add_executable` Named targets/tests: `AppDD`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are mostly implicit in CMake itself: built-in commands, generator properties, and whatever toolchain the test enables.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiIntegrity/GhsMultiIntegrityDDInt/Int/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
