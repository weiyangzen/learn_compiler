# Research: sources/gcc/config/bitfields.m4

## Purpose
`bitfields.m4` probes whether the declared type of a bitfield affects structure alignment on the current compiler/ABI.

## Important APIs/data structures
It defines one macro, `gt_BITFIELD_TYPE_MATTERS`, caches the result in `gt_cv_bitfield_type_matters`, and may define `HAVE_BITFIELD_TYPE_MATTERS`.

## Control flow
The macro compiles two structs: one with a `char` bitfield and one with a `long long int` bitfield. A compile-time array-size assertion checks whether the second struct becomes larger, implying alignment depends on the bitfield type. Success defines `HAVE_BITFIELD_TYPE_MATTERS`.

## Dependencies
The macro depends on Autoconf compile tests and the active C compiler's ABI/layout rules.

## Integration points
Generated configuration headers can use the result to adjust GCC or gettext-related code that cares about binary layout assumptions.

## Risks
The test is intentionally narrow and reduces a broad ABI question to one representative pair of struct definitions. Exotic compilers or nonstandard packing modes may not be captured fully.

## Test/build signals
Signals are the configure cache result and the presence or absence of `HAVE_BITFIELD_TYPE_MATTERS` in generated headers.
