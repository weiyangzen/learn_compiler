# Research: sources/cmake/Tests/RunCMake/LinkerSelection/CustomLinkerType.cmake

## Purpose
This CMake script encodes a focused `LinkerSelection` test case. It uses commands such as `enable_language, set, add_executable, set_property, if` to exercise one code path and capture expected behavior.

## Important APIs/Data Structures
Primary CMake commands: `enable_language, set, add_executable, set_property, if, endif, cmake_path, else`. Key variables referenced: `CMAKE_C_USING_LINKER_LLD, CMAKE_CUDA_USING_LINKER_LLD, CMAKE_Swift_USING_LINKER_LLD, CMAKE_C_USING_LINKER_FOO_C, CMAKE_CUDA_USING_LINKER_FOO_CUDA, CUDA_LINKER, CMAKE_Swift_USING_LINKER_FOO_Swift, Swift_LINKER, CMAKE_CURRENT_BINARY_DIR, LINKER_TYPE_OPTION`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `set, add_executable, set_property, if, endif` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `main.c, /LINKER_TYPE_OPTION.cmake`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `LinkerSelection` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, set, add_executable, set_property, if, endif`. Companion artifacts mentioned in-file: `main.c, /LINKER_TYPE_OPTION.cmake`. File snapshot: enable_language(C) set(CMAKE_C_USING_LINKER_FOO_C "${CMAKE_C_USING_LINKER_LLD}") add_executable(main main.c)
