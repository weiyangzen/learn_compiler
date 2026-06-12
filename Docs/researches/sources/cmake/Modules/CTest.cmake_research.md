# Research: sources/cmake/Modules/CTest.cmake

## Purpose
- Enables CTest-driven testing and dashboard submission support, defines the `BUILD_TESTING` option, discovers update/memory/coverage tools, and prepares dashboard-related variables and targets.

## Important APIs/Data Structures
- Public configure-time entrypoints inside the file are `option(BUILD_TESTING ...)` and `GET_VS_VERSION_STRING(generator var)`.
- Internal helper macros include `SET_IF_NOT_SET`, `SET_IF_SET`, and `SET_IF_SET_AND_NOT_SET`.
- Important state includes `NIGHTLY_START_TIME`, `SUBMIT_URL`, `UPDATE_TYPE`, `UPDATE_COMMAND`, `MAKECOMMAND`, `SITE`, `BUILDNAME`, `DART_TESTING_TIMEOUT`, retry settings, and discovered tool paths such as `GITCOMMAND` or `MEMORYCHECK_COMMAND`.

## Control Flow
- The module always defines `BUILD_TESTING` and includes `CTestUseLaunchers`.
- When testing is enabled, it enables testing, loads `CTestConfig.cmake` and optionally `DartConfig.cmake`, fills defaults for submission and nightly settings, infers source-control type from the working tree, and finds the matching update command.
- It then discovers memory-check and coverage tools, derives site/build names from host and generator information, computes the default build command, marks many variables advanced, and includes `CTestTargets` when not already running under Dart/CTest.

## Dependencies
- Depends on `CTestUseLaunchers`, `CTestTargets`, optional project-local `CTestConfig.cmake` and `DartConfig.cmake`, source-control tools, and standard CMake commands like `build_command` and `enable_testing`.

## Integration Points
- Included from the top-level project to gate test creation with `BUILD_TESTING` and to prepare `ctest` dashboard submissions to CDash or legacy Dart servers.

## Risks
- Behavior changes based on repository layout, generator, local tools, and optional config files, so dashboard metadata can vary across environments.
- Submission URL composition falls back to assembling pieces from several variables; partial configuration can generate malformed endpoints.

## Test/Build Signals
- Positive signals are enabled testing, discovered update/build/submission tools, and generated dashboard targets/macros.
- Missing SCM tools, absent coverage/memory tools, or misconfigured dashboard variables usually surface as empty cache entries or later `ctest` runtime failures rather than immediate fatal errors.
