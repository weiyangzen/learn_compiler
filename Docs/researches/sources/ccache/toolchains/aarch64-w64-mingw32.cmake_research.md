# Research: sources/ccache/toolchains/aarch64-w64-mingw32.cmake

## Purpose
This toolchain file configures cross-compilation to Windows using an `aarch64-w64-mingw32` GCC toolchain and derives the target root from the discovered compiler location.

## Important APIs/Data Structures
- `CMAKE_SYSTEM_NAME Windows`
- `TOOLCHAIN_PREFIX aarch64-w64-mingw32`
- `CMAKE_C_COMPILER` and `CMAKE_CXX_COMPILER` point to the prefixed GCC/G++ executables.
- `find_program(CC_LOCATION ...)` locates the actual compiler binary without root-path interference.
- `get_filename_component(... ABSOLUTE)` computes a prefix path used as `CMAKE_FIND_ROOT_PATH`.

## Control Flow
The file sets the target system and compiler names, resolves the real compiler path, derives a sibling prefix directory, stores that as `CMAKE_FIND_ROOT_PATH`, and then configures CMake to search libraries/includes only inside that target root while keeping program lookup on the host.

## Dependencies
It depends on the `aarch64-w64-mingw32-gcc` and `g++` programs being installed in a layout where the sysroot can be found relative to the compiler directory.

## Integration Points
Used as a CMake toolchain file for cross-building Windows/aarch64 artifacts of ccache or its tests.

## Risks
The inferred root-path logic assumes a specific filesystem layout around the compiler binary; nonstandard package layouts can break include/library discovery even if the compiler itself is found.

## Test/Build Signals
Successful `find_program` resolution and subsequent target library/header discovery are the relevant build signals.
