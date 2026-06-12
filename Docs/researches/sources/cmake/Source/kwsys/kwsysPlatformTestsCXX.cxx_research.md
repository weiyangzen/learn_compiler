# Research: sources/cmake/Source/kwsys/kwsysPlatformTestsCXX.cxx

## Purpose
`kwsysPlatformTestsCXX.cxx` is the C++ probe source used to discover optional POSIX, Unix, GNU, and C++ ABI features required by kwsys.

## Important APIs/Data Structures
Each probe is wrapped in a `#ifdef TEST_KWSYS_...` block and exercises one specific API or struct field. The tested features include `stat.st_mtim`, `stat.st_mtimespec`, `setenv`, `unsetenv`, `environ` visibility, `getloadavg`, `getrlimit64`, `utimes`, `utimensat`, `backtrace`, `dladdr`, `abi::__cxa_demangle`, and `<ext/stdio_filebuf.h>`.

## Control Flow
The file has no shared runtime logic. CMake enables one block at a time by defining a `TEST_...` macro, and the compiler or runtime success of that block becomes the feature result. Some blocks inject `_GNU_SOURCE` to expose GNU APIs, and some add platform-specific compile guards to reject known unsupported combinations.

## Dependencies
Dependencies are entirely per-probe and include `<sys/stat.h>`, `<stdlib.h>`, `<execinfo.h>`, `<dlfcn.h>`, `<cxxabi.h>`, `<sys/resource.h>`, `<sys/time.h>`, and `<ext/stdio_filebuf.h>`. The demangling and backtrace probes are explicitly tied to GNU-like environments.

## Integration Points
The macros in `kwsysPlatformTests.cmake` compile or run this file to produce feature variables that feed implementation branches. Several of the probed capabilities are visibly consumed in `SystemTools.cxx`, and `TEST_KWSYS_CXX_HAS_GETLOADAVG` is annotated as matching `SystemInformation.cxx`.

## Risks
Feature probes that merely compile can overstate runtime support, especially for APIs exposed by headers but unavailable in the target runtime or ABI. The file already encodes some compiler/OS exclusions, which is a signal that the matrix is known to be brittle.

## Test/Build Signals
This file is pure configure-time instrumentation. A successful compile or run of a given block becomes the build signal that enables corresponding conditional code in kwsys.
