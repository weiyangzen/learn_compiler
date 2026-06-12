# Research: sources/ccache/toolchains/riscv64-linux-gnu.cmake

## Purpose
This toolchain file configures cross-compilation for Linux on `riscv64` using a `riscv64-linux-gnu` GCC toolchain.

## Important APIs/Data Structures
- `CMAKE_SYSTEM_NAME Linux`
- `CMAKE_SYSTEM_PROCESSOR riscv64`
- `TOOLCHAIN_PREFIX riscv64-linux-gnu`
- Cross compilers are `${TOOLCHAIN_PREFIX}-gcc` and `${TOOLCHAIN_PREFIX}-g++`
- Find-root mode settings prefer host programs and target-only libraries/includes.

## Control Flow
The file sets target identity, compiler executables, and CMake search policies. There is no branching or computed path logic.

## Dependencies
It depends on the `riscv64-linux-gnu` cross toolchain being installed and accessible in `PATH`.

## Integration Points
Used as a `CMAKE_TOOLCHAIN_FILE` when configuring ccache for `riscv64` Linux builds.

## Risks
As with the other Linux toolchain file, it assumes the compiler already knows its sysroot and that no explicit `CMAKE_FIND_ROOT_PATH` is needed.

## Test/Build Signals
The signal is successful cross-compiler detection and generation of a usable build system for the target architecture.
