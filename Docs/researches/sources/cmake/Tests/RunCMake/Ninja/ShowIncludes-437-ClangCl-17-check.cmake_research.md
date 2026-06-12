# Research: sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-ClangCl-17-check.cmake

## Purpose
This file is a post-configure or post-build assertion script for the `ShowIncludes-437-ClangCl-17` case. It inspects generated Ninja/CMake artifacts, accumulates failures in `RunCMake_TEST_FAILED`, and turns a modeled generator behavior into an explicit pass/fail check. The script is 3 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `set`, `include`.
- Included modules/scripts: `${CMAKE_CURRENT_LIST_DIR}/ShowIncludes-check.cmake`.
- Important state variables: `expect`.

## Control Flow
The script executes as an assertion pass after the case has already configured or built. Its observable flow is `set` -> `include`, usually reading generated files, matching expected strings or regexes, optionally invoking Ninja directly, and appending descriptive text to `RunCMake_TEST_FAILED` before returning control to the harness.

## Dependencies
- Included scripts/modules: `${CMAKE_CURRENT_LIST_DIR}/ShowIncludes-check.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-check.cmake`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-ClangCl-17.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-check.cmake`.

## Risks
- Checks often match exact build-file fragments or command output, so they can become brittle when Ninja/CMake rewrites formatting without changing semantics.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-ClangCl-17.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes.cmake`.
