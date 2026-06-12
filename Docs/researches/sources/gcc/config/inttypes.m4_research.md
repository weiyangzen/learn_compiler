# Research: sources/gcc/config/inttypes.m4

## Purpose
`inttypes.m4` performs a minimal existence and usability check for `<inttypes.h>`.

## Important APIs/Data Structures
The file defines `gt_HEADER_INTTYPES_H`, caches `gt_cv_header_inttypes_h`, and emits `HAVE_INTTYPES_H` when the header compiles in a trivial translation unit.

## Control Flow
The macro runs `AC_TRY_COMPILE` with `#include <inttypes.h>`. Success sets the cache variable to `yes` and defines `HAVE_INTTYPES_H`; failure leaves the define unset.

## Dependencies
It depends only on the compiler and standard headers. No link or run tests are involved.

## Integration Points
This is a prerequisite for other portability macros, notably `gt_INTTYPES_PRI`, that need to know whether the system exposes C99 integer-format support.

## Risks
The macro confirms that the header compiles, not that every typedef or macro inside is standards-compliant. Downstream code may still need narrower feature checks.

## Test/Build Signals
The configure line `checking for inttypes.h` is the main signal. A positive result defines `HAVE_INTTYPES_H`.
