# Research: sources/gcc/libgcc/config/libbid/bid128_next.c

## Purpose
This file implements the decimal128 neighborhood operations `bid128_nextup`, `bid128_nextdown`, and `bid128_nextafter`. These routines return the adjacent representable BID decimal128 value in a requested direction while preserving IEEE-style behavior for NaNs, infinities, zeros, overflow, and underflow.

## Important APIs/data structures
The public APIs are the three functions above. Internally the code works with `UINT128` BID encodings, unpacked sign/exponent/coefficient fields, and decimal-digit metadata derived from the `nr_digits` table. `nextafter` also uses comparison helpers such as `bid128_quiet_equal`, `bid128_quiet_greater`, and `bid128_quiet_not_equal`, plus temporary `UINT128` values for threshold checks against the smallest normal magnitude.

## Control flow
`nextup` and `nextdown` share the same algorithmic shape: canonicalize special values, treat non-canonical finite encodings as zero, map signed zero to the smallest positive or negative finite value, detect transitions at `MAXFP`/`MINFP`, and otherwise adjust the coefficient by one unit in the last place. When the coefficient has fewer than 34 digits, they first left-scale it with powers of ten so the step is taken at the preferred exponent, then repair coefficient overflow/underflow by shifting one decimal digit into the exponent. `nextafter` first resolves NaNs and infinities, then uses the quiet comparison helpers to decide whether to return `x` with `y`’s sign, `nextdown(x)`, or `nextup(x)`. After that it raises overflow if a finite input stepped into infinity, and raises underflow/inexact if the result moved into the subnormal interval.

## Dependencies
The file depends on `bid_internal.h` for masks, return macros, exception flags, multiplication helpers, and digit-count tables. `nextafter` depends on the comparison layer elsewhere in libbid rather than reimplementing relational semantics. The code uses table-driven scaling through `ten2k64`, `ten2k128`, and `nr_digits`, and it explicitly manipulates exception flags through `*pfpsf`.

## Integration points
These functions are tightly integrated with the rest of libbid’s comparison and classification behavior. `nextafter` trusts the quiet comparison entry points to define ordering, and its overflow/underflow signaling must match the runtime’s broader exception model. Callers from compiler-generated decimal code will observe exact ABI and flag semantics here, so this file is part of the language-visible runtime surface.

## Risks
The biggest maintenance risk is duplicated logic between `nextup` and `nextdown`; they mirror one another with sign-dependent inversions and special-case boundaries, so a subtle bug fix in one can be missed in the other. Another risk is the dependence on hard-coded BID encodings for `MAXFP`, `MINFP`, infinity, and threshold constants. `nextafter` also temporarily calls comparison routines while saving and restoring flags, so changes to that protocol could accidentally leak exception state.

## Test/build signals
The file defines `BID_128RES` and includes only `bid_internal.h`, indicating a core runtime component. There are no file-local tests. Strong regression cases would cover zero crossings, maximal finite to infinity transitions, minimal finite to signed zero transitions, underflow flagging for subnormal steps, signaling NaNs, and redundant encodings that represent the same numerical value.
