# Research: sources/cmake/Tests/FindPackageCMakeTest/FindRecursiveA.cmake

## Purpose
This file locates RecursiveA and wires the result into the test build.

## Important APIs/Data Structures
- CMake commands: find_package.

## Control Flow
- Runs `find_package` for RecursiveA before consumers are declared.

## Dependencies
- External package discovery depends on: RecursiveA.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- Contributes mock package/module behavior for CMake`s `find_package` regression coverage.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.
- Optional discovery paths may allow partial configuration success that hides missing features until later commands run.

## Test/Build Signals
- Positive configuration requires `find_package` to resolve RecursiveA.
