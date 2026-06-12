# Research: sources/cmake/Tests/RunCMake/FPHSA/NameMismatch.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for FindPackageHandleStandardArgs version, component, and naming diagnostics. Representative cases: BadFoundVar, BeforeProject-Error, BeforeProject-Missing, NameMismatch, any_version_find_0, any_version_VERSION_cache_variable.

## Important APIs/Data Structures
- Key CMake commands: `set`, `find_package`.
- Important state variables: `CMAKE_MODULE_PATH`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Depends on suite-level command patterns such as `set`, `run_cmake`, `include`, `find_package`, `find_package_handle_standard_args`, `if`.

## Integration Points
- Shares a case name with adjacent fixtures like `sources/cmake/Tests/RunCMake/FPHSA/FindNameMismatch.cmake`, indicating a configure/build/output assertion pipeline.
- Lives under the `FPHSA` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
