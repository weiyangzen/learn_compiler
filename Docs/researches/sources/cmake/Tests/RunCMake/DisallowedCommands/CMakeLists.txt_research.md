# Research: sources/cmake/Tests/RunCMake/DisallowedCommands/CMakeLists.txt

## Purpose
Provides the minimal project entry point or fixture target graph consumed by the suite. RunCMake policy suite checking that commands forbidden by newer policies fail with the expected diagnostics. Representative cases: ${p}-NEW.

## Important APIs/Data Structures
- Key CMake commands: `cmake_minimum_required`, `project`, `include`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `${RunCMake_TEST}.cmake`.
- Depends on suite-level command patterns such as `include`, `subdir_depends`, `use_mangled_mesa`, `load_command`, `output_required_files`, `export_library_dependencies`.

## Integration Points
- Lives under the `DisallowedCommands` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- As a fixture `CMakeLists.txt`, it is the project that the suite configures or builds to surface the targeted behavior.
