# Research: sources/cmake/Utilities/cmcurl/CMake/win32-cache.cmake

## Purpose
This module pre-fills curl feature-detection results for Windows targets, covering both MinGW and MSVC-style builds. It replaces many configure probes with known Windows-specific capability decisions and some hard-coded type sizes.

## Important APIs/data structures
- `HAVE_*` variables for API, header, socket, and libc capability decisions, for example `HAVE_CLOSESOCKET`, `HAVE_IOCTLSOCKET_FIONBIO`, `HAVE_SYS_TYPES_H`, and `HAVE_STDATOMIC_H`.
- `curl_prefill_type_size(...)`: macro from `Macros.cmake` used to declare size-related detection results.
- Branching variables: `WIN32`, `MINGW`, `MSVC`, `MSVC_VERSION`, `CMAKE_C_COMPILER_ID`, `CMAKE_C_COMPILER_VERSION`, `CMAKE_SIZEOF_VOID_P`.
- Size and type pseudo-cache variables such as `SIZEOF_INT`, `SIZEOF_CURL_SOCKET_T`, and `HAVE_FILE_OFFSET_BITS`.

## Control flow
The file starts with a hard guard that rejects non-Windows inclusion. It then splits early between `MINGW` and non-MinGW environments to establish which POSIX-like wrappers exist, and adds an MSVC-specific nested branch for `stdbool.h`, `basename`, and related compatibility values.

Next it determines whether standard atomics are available based on compiler family and version, then assigns a long linear block of Windows capability defaults. The final section pre-fills type-size results using `curl_prefill_type_size()`, with a further split between MSVC and MinGW for `SSIZE_T`, `OFF_T`, and `HAVE_FILE_OFFSET_BITS`.

## Dependencies
- Must be included after `Macros.cmake`, because it calls `curl_prefill_type_size()`.
- Relies on CMake platform/compiler variables such as `WIN32`, `MINGW`, `MSVC`, `MSVC_VERSION`, `CMAKE_C_COMPILER_ID`, `CMAKE_C_COMPILER_VERSION`, and `CMAKE_SIZEOF_VOID_P`.
- Intended to satisfy later configure logic that expects traditional curl `HAVE_*` and `SIZEOF_*` symbols.

## Integration points
- Loaded from [sources/cmake/Utilities/cmcurl/CMakeLists.txt](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/CMakeLists.txt:808) when `_CURL_PREFILL` is enabled on Windows.
- Depends on [sources/cmake/Utilities/cmcurl/CMake/Macros.cmake](/home/sansha-2/Github/learn_compiler/sources/cmake/Utilities/cmcurl/CMake/Macros.cmake:80) for `curl_prefill_type_size`.
- Influences later generated configuration and compile decisions for the vendored `cmcurl` library.

## Risks
- Hard-coded Windows availability assumptions can lag behind modern Windows SDKs or alternate CRT combinations, especially for networking and time-related APIs.
- The atomics decision is compiler-version based rather than header-probe based, so unusual toolchain packaging could make `HAVE_STDATOMIC_H` inaccurate.
- Type-size assumptions are correct for mainstream Win32/Win64 toolchains but can break on niche ABIs or when `_USE_32BIT_TIME_T` and related CRT toggles change behavior.
- As with the Unix prefill file, wrong values can silently steer curl into the wrong code path because they bypass active detection.

## Test/build signals
- Emits a `FATAL_ERROR` if included outside Windows builds.
- Successful Windows configuration with `_CURL_PREFILL` enabled should show fewer feature probes, because many results are already injected.
- The presence of explicit comments around `TIME_T` and mingw-w64 versions signals that these values are expected to be scrutinized when toolchains change.
