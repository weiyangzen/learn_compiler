# Research: sources/gcc/libffi/src/debug.c

## Purpose
This file contains libffi's small debugging and assertion support layer. It centralizes assertion failure handling and structural validation for `ffi_type` descriptors.

## Important APIs/Data Structures
- `ffi_stop_here(void)`: intentional no-op breakpoint target for debuggers.
- `ffi_assert(const char *expr, const char *file, int line)`: prints a formatted assertion failure, calls `ffi_stop_here`, then aborts.
- `ffi_type_test(ffi_type *a, const char *file, int line)`: validates invariants of an `ffi_type`.
- Data structure under test: `ffi_type`, especially `type`, `size`, `alignment`, and `elements`.

## Control Flow
- `ffi_assert` is only meant to be reached through `FFI_ASSERT` macros; it emits the failed expression and source location to `stderr`, then intentionally hands control to a breakpoint site before terminating the process.
- `ffi_type_test` performs a sequence of `FFI_ASSERT_AT` checks:
  - pointer must be non-null
  - type tag must be in range
  - non-void types must have nonzero size and alignment
  - struct/complex types must have `elements`
  - complex types must expose exactly one element followed by a null terminator

## Dependencies
- Headers: `ffi.h`, `ffi_common.h`, `stdlib.h`, `stdio.h`.
- Relies on assertion macros such as `FFI_ASSERT_AT` and the `NORETURN` annotation from libffi headers.

## Integration Points
- Backends such as `cris/ffi.c` call `ffi_type_test` during CIF preparation to reject malformed aggregate descriptions early.
- `ffi_stop_here` exists specifically to improve interactive debugging of libffi failures.

## Risks
- Assertions abort the process, which is appropriate for internal invariant violations but unsuitable as recoverable API error handling.
- The checks are structural, not semantic for every ABI; a type can pass here and still be mishandled by a backend with incomplete aggregate support.

## Test/Build Signals
- The file itself is the debug signal: failure messages include file and line information, and `ffi_stop_here` provides a stable breakpoint target.
- There are no dedicated tests in the file; its correctness is usually exercised indirectly when invalid type definitions are intentionally fed into libffi tests.
