# Research: sources/cmake/Tests/RunCMake/property_init/TargetsWithArtifact.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `property_init` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for initial target-property values across target kinds and artifact-producing commands.

## Important APIs/Data Structures
Primary commands: `set()`, `per_config()`, `prepare_target_types()`, `run_property_tests()`. Notable variables/properties: `CMAKE_CURRENT_BINARY_DIR`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `set()` -> `per_config()` -> `prepare_target_types()` -> `run_property_tests()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `property_init` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
The listed suite harness invokes this case via `run_cmake(TargetsWithArtifact)` semantics.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
