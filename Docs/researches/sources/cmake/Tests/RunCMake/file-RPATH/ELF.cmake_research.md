# Research: sources/cmake/Tests/RunCMake/file-RPATH/ELF.cmake

## Purpose
This CMake script defines or exercises the `ELF` scenario in the `file-RPATH` test area. It uses commands such as `set, include` to probe one narrow behavior contract.

## Important APIs/Data Structures
Primary CMake commands: `set, include`. Key variables referenced: `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `set` and continues through `include` as conditions, loops, and helpers permit.

## Dependencies
Included CMake modules: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`. Referenced companion files: `/Common.cmake`. It also depends on the shared RunCMake helpers, active generator/toolchain behavior, and any test artifacts prepared by sibling scripts.

## Integration Points
It integrates with sibling `*-stderr.txt`, `*-stdout.txt`, `*-result.txt`, source fixtures, and the local `RunCMakeTest.cmake` driver in `file-RPATH`.

## Risks
Small command, policy, or generator changes can silently shift expected behavior contracts.

## Test/Build Signals
Build/test activity is implied through commands `set, include`. File snapshot: set(dynamic elf32lsb.bin elf32msb.bin elf64lsb.bin
