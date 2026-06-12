# Research: sources/cmake/Utilities/cmcurl/CMake/CurlTests.c

## Purpose
This source file is the shared probe body for many curl feature tests run through `try_compile`. It encodes small compile-time or compile-and-link checks for platform APIs, function signatures, constants, and type properties.

## Important APIs/Data Structures
The file contains many `#ifdef`-guarded `main()` variants keyed by defines such as `HAVE_FCNTL_O_NONBLOCK`, `HAVE_GETHOSTBYNAME_R_*`, `HAVE_IOCTL_FIONBIO`, `HAVE_GLIBC_STRERROR_R`, `HAVE_POSIX_STRERROR_R`, `HAVE_CLOCK_GETTIME_MONOTONIC`, `HAVE_ATOMIC`, and `HAVE_WIN32_WINNT`.

## Control Flow
Only one probe path is active per `try_compile` invocation because the surrounding CMake logic defines a single test macro. Each branch includes just enough headers and code to force the compiler or linker to accept or reject a platform capability, signature, or constant shape.

## Dependencies
It depends on the host C library, system headers, socket APIs, Windows headers, and compiler builtins as applicable to the active probe. It is typically invoked through `Macros.cmake` and possibly other cmcurl configuration scripts.

## Integration Points
`Macros.cmake` points `try_compile()` at this file through `curl_internal_test`, making it the backbone of many cache variables used later in curl’s build configuration. `OtherTests.cmake` performs separate inline source checks, but this file remains the reusable probe corpus.

## Risks
Because the file multiplexes many probes behind macros, accidental edits can break unrelated platform checks. Some probes intentionally rely on compilation failure or on exact return-type semantics, so compiler extensions or warning policies can change outcomes in surprising ways.

## Test/Build Signals
This file is itself a build-signal generator rather than a conventional runtime test. The important outputs are the cached `HAVE_*` variables produced by successful or failed `try_compile` calls.
