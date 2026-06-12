# Research: sources/gcc/libffi/testsuite/libffi.call/float2.c

## Purpose
Checks returning `long double` from a function that takes a `float`. It targets long-double return marshalling, which is historically fragile on some compiler/OS pairs.

## Important APIs/Data Structures
- Test function `ldblit(float) -> long double`.
- Uses `LDBL_EPSILON` for tolerance.
- Tracks `ld` and `original` to compare ffi and direct results.

## Control Flow
- Builds a one-argument CIF returning `ffi_type_longdouble`.
- Initializes the input float, optionally suppresses `printf` on SunOS/GCC, and calls the function directly and via `ffi_call`.
- Computes the absolute difference manually and accepts results within `LDBL_EPSILON`.

## Dependencies
- `ffitest.h`, `<float.h>`, and `<math.h>`.
- Platform-specific guard for problematic SunOS/GCC long-double support.

## Integration Points
- Extends the return-value regression set from `double` into `long double`.
- The conditional print suppression documents a known runtime-library weakness separate from libffi itself.

## Risks
- Long-double formats vary substantially across targets.
- The test intentionally carries a platform-specific workaround, so its diagnostic output differs by environment.

## Test/Build Signals
- Prints `long double return value tests ok!` on success.
- The explicit SunOS/GCC skip comments are strong signals that this area has non-libffi platform hazards.
