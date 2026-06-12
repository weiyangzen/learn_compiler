# Research: sources/cmake/Tests/RunCMake/Ninja/Intl-build-check.cmake

## Purpose
This file is a post-configure or post-build assertion script for the `Intl-build` case. It inspects generated Ninja/CMake artifacts, accumulates failures in `RunCMake_TEST_FAILED`, and turns a modeled generator behavior into an explicit pass/fail check. The script is 5 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `include`, `set`, `if`, `endif`.
- Included modules/scripts: `${RunCMake_SOURCE_DIR}/Intl-common.cmake`.
- Important state variables: `output`, `RunCMake_TEST_FAILED`.

## Control Flow
The script executes as an assertion pass after the case has already configured or built. Its observable flow is `include` -> `set` -> `if` -> `endif`, usually reading generated files, matching expected strings or regexes, optionally invoking Ninja directly, and appending descriptive text to `RunCMake_TEST_FAILED` before returning control to the harness.

## Dependencies
- Included scripts/modules: `${RunCMake_SOURCE_DIR}/Intl-common.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/Ninja/Intl-common.cmake`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- The script depends on the shared `RunCMake` testing helpers provided by the broader CMake test harness.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/Ninja/Intl.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/Ninja/Intl-common.cmake`.

## Risks
- Checks often match exact build-file fragments or command output, so they can become brittle when Ninja/CMake rewrites formatting without changing semantics.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/Ninja/Intl.cmake`.
