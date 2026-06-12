# Research: sources/gcc/config/inttypes_h.m4

## Purpose
`inttypes_h.m4` is a stricter `<inttypes.h>` validation macro that specifically requires the header to coexist with `<sys/types.h>` and declare `uintmax_t`.

## Important APIs/Data Structures
The macro `jm_AC_HEADER_INTTYPES_H` caches `jm_ac_cv_header_inttypes_h` and defines `HAVE_INTTYPES_H_WITH_UINTMAX` on success.

## Control Flow
It compiles a short test including both `<sys/types.h>` and `<inttypes.h>` and declaring a `uintmax_t` variable. If that succeeds, the macro emits the compatibility define.

## Dependencies
The probe depends on both headers being present and non-conflicting. It is more discriminating than a simple header existence test.

## Integration Points
Consumers can use `HAVE_INTTYPES_H_WITH_UINTMAX` when they need the stronger guarantee that `uintmax_t` is available through the standard header combination commonly used in portable code.

## Risks
This macro may reject partially working systems that provide most `inttypes.h` content but not the exact `uintmax_t` contract expected here. That is intentional but narrows portability.

## Test/Build Signals
The main configure signal is the `checking for inttypes.h` cache result; the effective output is whether `HAVE_INTTYPES_H_WITH_UINTMAX` gets defined.
