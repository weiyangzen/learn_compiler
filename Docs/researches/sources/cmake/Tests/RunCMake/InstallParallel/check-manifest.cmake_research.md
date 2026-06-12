# Research: sources/cmake/Tests/RunCMake/InstallParallel/check-manifest.cmake

## Purpose
This CMake script encodes a focused `InstallParallel` test case. It uses commands such as `if, set, endif, file, list` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `if, set, endif, file, list`. Key variables referenced: `INSTALL_MANIFEST, INSTALL_COUNT, len`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `if` and continues through `set, endif, file, list` as conditions and helper calls permit.

## Dependencies
It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `InstallParallel` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `if, set, endif, file, list`. File snapshot: if (NOT EXISTS ${INSTALL_MANIFEST}) set(RunCMake_TEST_FAILED "Install manifest not generated: ${INSTALL_MANIFEST}") endif()
