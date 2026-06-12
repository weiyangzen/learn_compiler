# Research: sources/cmake/Utilities/Sphinx/CTestConfig.cmake

## Purpose
This CTest configuration fragment describes how the standalone Sphinx documentation subtree submits dashboard results. It pins the project identity, nightly rollover time, and CDash submission endpoint used when documentation builds are driven through CTest/CDash rather than the top-level project.

## Important APIs/Data Structures
- `CTEST_PROJECT_NAME`, `CTEST_NIGHTLY_START_TIME`, `CTEST_DROP_SITE`, and related variables are the entire data model.
- The file deliberately normalizes `CTEST_DROP_METHOD` to `http` unless the caller already requested `https`.

## Control Flow
- The file executes linearly: assign project metadata, conditionally normalize `CTEST_DROP_METHOD`, then populate the rest of the CDash submission fields.
- There are no functions or macros; the only branch is the `if(NOT CTEST_DROP_METHOD STREQUAL "https")` override.

## Dependencies
- It depends on CTest/CMake honoring the conventional `CTEST_*` variable names.
- It assumes `open.cdash.org` and the `project=CMake` submission path remain valid.

## Integration Points
- The file integrates standalone documentation builds with the same CDash project identity used by the main CMake project.
- The opening comment notes that a sibling `CTestConfig.cmake` must be kept in sync, so this file participates in a duplicated configuration contract.

## Risks
- If the CDash endpoint or transport policy changes, this file will silently send results to the wrong place or fail at submission time.
- The duplicated config warning means edits can drift if maintainers update only one copy.

## Test/Build Signals
- The best signal is whether a CTest-driven Sphinx build can submit to CDash with the expected project name and nightly grouping.
- Because the file has no local checks, most failures appear only during dashboard submission.
