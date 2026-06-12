# Research: sources/cmake/Source/kwsys/kwsysPlatformTests.cmake

## Purpose
`kwsysPlatformTests.cmake` defines the CMake macro layer that compiles or runs small probe programs to discover platform features needed by kwsys.

## Important APIs/Data Structures
The key entry points are `KWSYS_PLATFORM_TEST`, `KWSYS_PLATFORM_TEST_RUN`, `KWSYS_PLATFORM_C_TEST`, `KWSYS_PLATFORM_C_TEST_RUN`, `KWSYS_PLATFORM_CXX_TEST`, `KWSYS_PLATFORM_CXX_TEST_RUN`, and `KWSYS_PLATFORM_INFO_TEST`. They manipulate cache-like variables such as `${var}`, `${var}_COMPILED`, `KWSYS_PLATFORM_TEST_DEFINES`, and `KWSYS_PLATFORM_TEST_LINK_LIBRARIES`.

## Control Flow
The compile-only path uses `try_compile`, logs the output, prints a yes/no status message, and normalizes the result into a `1` or `0` variable with optional inversion. The run path uses `try_run`, distinguishes compile failure from runtime failure, and then performs the same inverted or non-inverted status mapping. `KWSYS_PLATFORM_INFO_TEST` additionally copies the compiled binary and extracts `INFO:[...]` strings with `file(STRINGS ...)`.

## Dependencies
The macros depend on CMake primitives such as `try_compile`, `try_run`, `file(APPEND)`, `message`, and `file(STRINGS)`. They assume the companion source files `kwsysPlatformTestsC.c` and `kwsysPlatformTestsCXX.cxx` contain `#ifdef TEST_<var>` blocks matching the probe variable names.

## Integration Points
This file is the build-time dispatcher for the two listed platform test sources. The feature results clearly feed compile-time branches in `SystemTools.cxx` and likely other kwsys implementation files through generated configuration headers.

## Risks
The result normalization is subtle because `try_run` treats exit code `0` as success while the macro later converts that to a logical `1`. Inverted probes add another layer of indirection. Logging also behaves differently on CMake versions before 3.26, so diagnosis quality depends on generator version.

## Test/Build Signals
This file itself is pure build logic. Its strongest signals are the status messages, the `CMakeOutput.log` and `CMakeError.log` append behavior on older CMake, and the creation of cached probe variables that gate conditional compilation elsewhere.
