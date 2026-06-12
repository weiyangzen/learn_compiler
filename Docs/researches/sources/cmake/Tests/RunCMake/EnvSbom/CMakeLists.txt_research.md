# Research: sources/cmake/Tests/RunCMake/EnvSbom/CMakeLists.txt

## Purpose
Provides the minimal project entry point or fixture target graph consumed by the suite. RunCMake suite for SBOM generation controlled through environment-driven export/install behavior. Representative cases: ${test}, ${test}-build, ${test}-install.

## Important APIs/Data Structures
- Key CMake commands: `cmake_minimum_required`, `project`, `include`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `${RunCMake_TEST}.cmake`.
- Depends on suite-level command patterns such as `include`, `project`, `file`, `set`, `run_cmake_install`, `list`.

## Integration Points
- Lives under the `EnvSbom` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- As a fixture `CMakeLists.txt`, it is the project that the suite configures or builds to surface the targeted behavior.
