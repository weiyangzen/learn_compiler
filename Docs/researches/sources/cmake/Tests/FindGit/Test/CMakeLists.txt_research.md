# Research: sources/cmake/Tests/FindGit/Test/CMakeLists.txt

## Purpose
This file locates Git and wires the result into the test build.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_test.
- Imported targets or namespaces referenced: Git::Git.
- Key CMake variables: CMAKE_COMMAND, GIT_EXECUTABLE, Git_VERSION, GIT_VERSION_STRING, CMAKE_CURRENT_LIST_DIR.

## Control Flow
- Starts by declaring the `TestFindGit NONE` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for Git before consumers are declared.
- Registers test entry points: test_git.

## Dependencies
- External package discovery depends on: Git.
- Linked/imported targets include: Git::Git.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`test_git` and peers) as the observable pass/fail integration point.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindGit NONE`.
- Test registrations present: test_git.
- Positive configuration requires `find_package` to resolve Git.
