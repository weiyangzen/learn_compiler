# Research: sources/cmake/Tests/RunCMake/ObjectLibrary/CheckTargetObjects.cmake

## Purpose
This file defines the `CheckTargetObjects` CMake test case in the `ObjectLibrary` suite. It configures a minimal project or target graph intended to exercise check target objects, usually by emitting generator state that sibling check or output fixtures validate. The case body is 32 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `add_library`, `add_custom_command`, `target_compile_definitions`, `add_executable`, `add_custom_target`.
- Declared build objects: targets `ExecObjs`, `StaticLib`, `SharedLib`, `check_exec_objs`.

## Control Flow
The case configures its behavior through the top-level sequence `add_library` -> `add_custom_command` -> `target_compile_definitions` -> `add_executable` -> `add_custom_target`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/ObjectLibrary/a.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/b.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/check_object_files.cmake`, `sources/cmake/Tests/RunCMake/ObjectLibrary/exe.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/ObjectLibrary/a.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/b.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/check_object_files.cmake`, `sources/cmake/Tests/RunCMake/ObjectLibrary/exe.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`.
- Configured targets: `ExecObjs`, `StaticLib`, `SharedLib`, `check_exec_objs`.
