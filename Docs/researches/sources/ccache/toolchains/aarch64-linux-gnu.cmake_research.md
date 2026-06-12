# Research: sources/ccache/toolchains/aarch64-linux-gnu.cmake

## Purpose
This CMake toolchain file configures cross-compilation for Linux on `aarch64` using an `aarch64-linux-gnu` GCC toolchain.

## Important APIs/Data Structures
- `CMAKE_SYSTEM_NAME Linux`
- `CMAKE_SYSTEM_PROCESSOR aarch64`
- `TOOLCHAIN_PREFIX aarch64-linux-gnu`
- `CMAKE_C_COMPILER` and `CMAKE_CXX_COMPILER` set to `${TOOLCHAIN_PREFIX}-gcc` and `-g++`
- `CMAKE_FIND_ROOT_PATH_MODE_*` restrict library/include lookup to the target root while leaving program lookup on the host.

## Control Flow
The file is declarative: it sets the target system identity, compiler prefix, compiler executables, and CMake find-root policies.

## Dependencies
It depends on the named cross-compiler executables being installed and visible in `PATH`.

## Integration Points
Developers or CI can pass this file to CMake with `-DCMAKE_TOOLCHAIN_FILE=...` to build ccache for `aarch64` Linux.

## Risks
The file does not define `CMAKE_FIND_ROOT_PATH`, sysroot, or extra linker paths, so it assumes the toolchain is packaged in a standard host layout. Missing cross toolchains will fail at configure time.

## Test/Build Signals
The main signal is successful CMake compiler detection and cross-build configuration for the specified target.
