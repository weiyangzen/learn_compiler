# Research: sources/cmake/Modules/CMakeDetermineSystem.cmake

## Purpose
This module determines host and target platform identity, handles toolchain-file inclusion for cross compilation, computes `CMAKE_SYSTEM*` and `CMAKE_HOST_SYSTEM*` variables, and writes `CMakeSystem.cmake` for fast reload. It is one of the earliest platform bootstrap steps in a CMake configure run.

## Important APIs/data structures
Core variables are `CMAKE_HOST_SYSTEM_NAME`, `CMAKE_HOST_SYSTEM_VERSION`, `CMAKE_HOST_SYSTEM_PROCESSOR`, `CMAKE_SYSTEM_NAME`, `CMAKE_SYSTEM_VERSION`, `CMAKE_SYSTEM_PROCESSOR`, `CMAKE_CROSSCOMPILING`, `CMAKE_TOOLCHAIN_FILE`, `CMAKE_SYSTEM`, `CMAKE_HOST_SYSTEM`, and `INCLUDE_CMAKE_TOOLCHAIN_FILE_IF_REQUIRED`. The file also caches `CMAKE_UNAME` and uses temporary processor-detection helpers for Darwin and Android.

## Control flow
It first probes host system version and processor details using `uname`, `getprop`, `sysctl`, or environment variables depending on host platform. It then resolves and includes an explicit toolchain file if one was requested, normalizing or searching relative paths, and uses the presence of `CMAKE_SYSTEM_NAME` or Windows CE metadata to decide whether the build is cross-compiling. Finally it includes `Platform/<system>-Determine`, synthesizes the combined `CMAKE_SYSTEM` and `CMAKE_HOST_SYSTEM` strings, logs the result, and writes `CMakeSystem.cmake` with optional toolchain-file replay support.

## Dependencies
The file depends on external host tools like `uname`, `getprop`, and `sysctl`, optional platform determination files under `Platform/`, and the template `CMakeSystem.cmake.in`. It also consumes user or toolchain-provided variables such as `CMAKE_TOOLCHAIN_FILE`, `CMAKE_VS_WINCE_VERSION`, and `CMAKE_PLATFORM_INFO_DIR`.

## Integration points
Nearly every later platform, compiler, and generator module consumes the system variables established here. The generated `CMakeSystem.cmake` is particularly important because `try_compile` and reconfigure paths include it to reproduce host/target context and toolchain-file side effects.

## Risks
This module mixes host detection, target-state inference, and toolchain replay, so partial overrides can produce confusing cross-compilation state if only some `CMAKE_SYSTEM_*` variables are set. It also relies on platform-specific command output and environment-variable conventions, which means uncommon host environments can degrade processor detection or silently fall back to `"unknown"`.

## Test/build signals
Successful runs produce populated host and target system variables plus a `CONFIGURE_LOG` entry describing the final system tuple(s) and a generated `CMakeSystem.cmake` in the platform info directory. Fatal errors mainly arise from missing toolchain files, while weaker failures show up as generic processor strings or unexpected `CMAKE_CROSSCOMPILING` resets accompanied by author warnings.
