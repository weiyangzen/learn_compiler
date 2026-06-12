# Research: sources/cmake/Tests/RunCMake/IntermediateDirStrategy/collides/CMakeLists.txt

## Purpose
This top-level test list configures the `collides` RunCMake fixture. It establishes the minimum CMake context and exposes the directory to the harness.

## Important APIs/Data Structures
Primary CMake commands: `add_library`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `add_library` and continues through `` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `lib1.c, lib2.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `collides` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior.

## Test/Build Signals
Build/test activity is implied through commands `add_library`. Companion artifacts mentioned in-file: `lib1.c, lib2.c`. File snapshot: add_library(CubeTestPluginLogic STATIC lib1.c) add_library(TeamworkServerBlobStoreUploadSessionStore STATIC lib2.c)
