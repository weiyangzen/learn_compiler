# Research: sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-check.cmake

## Purpose
This file is a post-configure or post-build assertion script for the `ShowIncludes` case. It inspects generated Ninja/CMake artifacts, accumulates failures in `RunCMake_TEST_FAILED`, and turns a modeled generator behavior into an explicit pass/fail check. The script is 17 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `set`, `if`, `return`, `endif`, `file`, `string`.
- Important state variables: `rules_ninja`, `RunCMake_TEST_FAILED`, `actual`.

## Control Flow
The script executes as an assertion pass after the case has already configured or built. Its observable flow is `set` -> `if` -> `return` -> `endif` -> `file` -> `string`, usually reading generated files, matching expected strings or regexes, optionally invoking Ninja directly, and appending descriptive text to `RunCMake_TEST_FAILED` before returning control to the harness.

## Dependencies
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- The script depends on the shared `RunCMake` testing helpers provided by the broader CMake test harness.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes.cmake`.
- Explicit references from other listed files come from `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-ClangCl-17-check.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-ClangCl-18-check.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-English-check.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-French-check.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-German-check.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-Italian-check.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-437-WineMSVC-check.cmake`, `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes-54936-Chinese-check.cmake`.

## Risks
- Checks often match exact build-file fragments or command output, so they can become brittle when Ninja/CMake rewrites formatting without changing semantics.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/Ninja/ShowIncludes.cmake`.
