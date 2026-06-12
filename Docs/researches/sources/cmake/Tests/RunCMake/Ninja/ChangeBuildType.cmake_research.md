# Research: sources/cmake/Tests/RunCMake/Ninja/ChangeBuildType.cmake

## Purpose
This CMake script defines reusable test logic around `change_build_type_subdir` and drives a targeted `Ninja` scenario through CMake commands such as `enable_language, function, set, add_subdirectory`.

## Important APIs/Data Structures
Defined macros/functions: `change_build_type_subdir`. Primary CMake commands: `enable_language, function, set, add_subdirectory, endfunction, change_build_type_subdir, include_directories, add_executable`. Key variables referenced: `CMAKE_CURRENT_SOURCE_DIR`.

## Control Flow
Execution is declarative and top-to-bottom. The main flow enters through `enable_language` and continues through `function, set, add_subdirectory, endfunction, change_build_type_subdir` as conditions and helper calls permit.

## Dependencies
Referenced companion files: `hello_sub_greeting.c`. It also depends on the shared RunCMake test environment, generator selection, and any commands invoked by the script.

## Integration Points
It integrates with sibling `*-check.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` files in `Ninja` and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver.

## Risks
Small command or policy changes can silently alter expected generator behavior. Branching and helper reuse increase the chance of missing generator-specific edge cases.

## Test/Build Signals
Build/test activity is implied through commands `enable_language, function, set, add_subdirectory, endfunction, change_build_type_subdir`. Companion artifacts mentioned in-file: `hello_sub_greeting.c`. File snapshot: enable_language(C) function(change_build_type_subdir) set(CMAKE_BUILD_TYPE Release)
