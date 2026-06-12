# Research: sources/gcc/gcc/wide-int-bitmask.h

## Purpose
`wide-int-bitmask.h` provides a tiny inline 128-bit bitmask utility used by GCC wide-int code. It is a lightweight helper rather than a full arbitrary-precision integer type.

## Important APIs/data structures
- `class wide_int_bitmask`
  - fields: `uint64_t low`, `uint64_t high`
  - constructors:
    - default zero mask
    - low-half initializer
    - full low/high initializer
  - operators:
    - `&=`, `|=`
    - unary `~`
    - binary `&`, `|`
    - shifts `<<`, `>>`
    - equality/inequality

## Control flow
- Everything is inline/constexpr in the header.
- Bitwise operators are straightforward fieldwise operations on `low` and `high`.
- Shift operators manually handle the `amount >= 64`, `amount == 0`, and cross-half carry cases:
  - left shift moves `low` into `high` when shifting across the 64-bit boundary;
  - right shift moves `high` into `low` symmetrically.
- No normalization or bounds checking exists beyond these branch cases.

## Dependencies
- Relies only on fixed-width integer support already visible in translation units that include it.
- No external GCC data structures are referenced.

## Integration points
- Intended as a helper inside the wide-int subsystem and related bitmask computations.
- Header-only design keeps call overhead low and allows compile-time folding in constant contexts.

## Risks
- The type is fixed at 128 bits; callers must not assume arbitrary width.
- Shift operators are non-`const` member functions, which is slightly unusual for pure transformations and may matter for API style but not semantics.
- Negative shift amounts are not handled; callers must pass valid nonnegative values.

## Test/build signals
- No tests or asserts are embedded here.
- Because it is header-only and constexpr-heavy, compilation failures or constant-folding regressions are the main build signal.
