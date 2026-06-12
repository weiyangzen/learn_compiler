# Research: sources/ccache/src/third_party/win32-compat/win32/mktemp.h

## Purpose
This header exposes the subset of BSD mktemp-style APIs that ccache needs from the Windows compatibility layer, including a test-only random source hook.

## Important APIs/Data Structures
- `int bsd_mkstemps(char* path, int slen);` creates a temporary file from a mutable template string with an optional suffix length.
- `void bsd_mkstemp_set_random_source(void (*)(void* buf, size_t n));` installs a custom random byte source for deterministic tests.
- The header uses `extern "C"` guards so the C implementation links cleanly into C++ test code and runtime code.

## Control Flow
This is only a declaration header. Its control flow is limited to C/C++ linkage wrapping and exposing the two functions to consumers.

## Dependencies
The file depends on `<stddef.h>` for `size_t` and on the implementation in `mktemp.c`.

## Integration Points
ccache C++ code and Windows unit tests include this header to call `bsd_mkstemps` and to override randomness when validating collision behavior. `test_bsdmkstemp.cpp` is the clearest integration point in the listed set.

## Risks
The header intentionally exposes a testing seam that should not be used in production code without care; a leaked custom random source would weaken temp-name generation. Since only `bsd_mkstemps` is declared here, other functions in `mktemp.c` remain internal from the perspective of this header.

## Test/Build Signals
The test hook is used directly by the Windows `bsd_mkstemps` unit test, which is a strong signal that the declared API is active and relied upon by the test suite.
