# Research: sources/gcc/config/stdint_h.m4

## Purpose
`stdint_h.m4` checks whether `<stdint.h>` is strong enough for portable use with `<sys/types.h>` and `uintmax_t`, similar to `inttypes_h.m4` but for the newer standard header.

## Important APIs/Data Structures
Its macro `jm_AC_HEADER_STDINT_H` caches `jm_ac_cv_header_stdint_h` and defines `HAVE_STDINT_H_WITH_UINTMAX` when the combined header test succeeds.

## Control Flow
Configure compiles a source that includes `<sys/types.h>` and `<stdint.h>` and declares a `uintmax_t` value. Success leads to the define; failure leaves it unset.

## Dependencies
The macro depends on both headers being available and non-conflicting, plus `uintmax_t` being declared by `<stdint.h>`.

## Integration Points
Consumers can use the define when they specifically need a trustworthy system `<stdint.h>` instead of generating a fallback header.

## Risks
As with the parallel `inttypes_h.m4` check, this is intentionally stricter than mere header existence and may reject partially conforming systems.

## Test/Build Signals
The main signal is whether `HAVE_STDINT_H_WITH_UINTMAX` is defined after the `checking for stdint.h` compile test.
