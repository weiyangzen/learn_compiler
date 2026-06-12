# Research: sources/gcc/libffi/testsuite/libffi.call/ffitest.h

## Purpose
Shared portability and assertion header for the `libffi.call` tests. It centralizes libffi includes, numeric comparison helpers, ABI attribute macros, and platform compatibility definitions used by most files in the directory.

## Important APIs/Data Structures
- Assertion macros: `CHECK`, `CHECK_FLOAT_EQ`, `CHECK_DOUBLE_EQ`.
- Calling-convention macros: `__STDCALL__`, `__THISCALL__`, `__FASTCALL__`, `__MSABI__`, `ABI_NUM`, `ABI_ATTR`.
- Constants like `MAX_ARGS`.
- Platform-format compatibility shims for `PRI*` macros and mmap-related feature gates.

## Control Flow
- Pulls in standard headers and `ffi.h`/`fficonfig.h`.
- Selectively includes `<stdint.h>` and `<inttypes.h>` based on configure probes.
- Defines comparison/assertion helpers and then layers many platform-specific formatting and ABI macro fallbacks.

## Dependencies
- Generated configuration header `fficonfig.h`.
- libffi public API header `ffi.h`.
- Configure-time feature macros such as `HAVE_STDINT_H`, `HAVE_MMAP_ANON`, and `HAVE_MMAP_DEV_ZERO`.

## Integration Points
- Nearly every `libffi.call` test includes this file, so its macros shape how ABIs are selected and how failures are reported.
- Some tests also depend on mmap-related helpers or integer-format fallback logic supplied here.

## Risks
- It is effectively part of the test ABI: changing macro definitions can alter calling convention coverage or result interpretation across many tests.
- Floating-point comparison uses epsilon-based checks that are appropriate for many tests but not universally; some tests still use exact equality explicitly.

## Test/Build Signals
- The header's many platform shims signal that the call tests are intended to run across a wide compiler/OS matrix.
- `CHECK` aborts immediately with the failed expression, which is the standard failure mode for the directory.
