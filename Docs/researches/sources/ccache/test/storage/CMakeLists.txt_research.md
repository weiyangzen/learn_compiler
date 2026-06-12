# Research: sources/ccache/test/storage/CMakeLists.txt

## Purpose
This CMake file groups the storage test infrastructure by adding the client and helper subdirectories that build the remote-storage test executables.

## Important APIs/Data Structures
- `add_subdirectory(client)`
- `add_subdirectory(helper)`

## Control Flow
There is no branching logic. Configuration simply descends into the `client` and `helper` build definitions.

## Dependencies
It depends on the sibling `client` and `helper` CMake files and their source trees.

## Integration Points
The parent `test/CMakeLists.txt` includes this directory so CTest-registered integration suites can rely on the helper binaries being built and locatable.

## Risks
The file is minimal, so the main risk is structural: renaming or relocating the child directories without updating this file would break the storage test build.

## Test/Build Signals
Successful configuration and build of both child targets is the relevant signal. This file itself is just the aggregator that makes that happen.
