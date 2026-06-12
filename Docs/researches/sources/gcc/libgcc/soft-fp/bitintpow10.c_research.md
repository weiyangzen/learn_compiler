# Research: sources/gcc/libgcc/soft-fp/bitintpow10.c

## Purpose
`bitintpow10.c` provides `_BitInt` support data and helpers for decimal-oriented `soft-fp` code. Its executable logic centers on `__bid_pow10bitint`, which materializes `10^n` into a `_BitInt` limb buffer for `n` in `[0, 6111]`. The file also publishes two dense lookup tables used when decimal floating-point code needs to translate between DPD-encoded 10-bit digit groups and ordinary decimal values.

## Important APIs/Data Structures
- The file includes `soft-fp.h` and `bitint.h`, so it builds on the limb definitions and endianness helpers established there.
- Preprocessor helpers:
  - `BIL_VAL`
  - `BIL_PAIR`
  - `BIL_OFF`
  - `BIL_SET2` through `BIL_SET15`
  These macros normalize literal limb layout for 32-bit vs. 64-bit limbs and for big-endian vs. little-endian limb ordering.
- `__bid_pow10bitint(UBILtype *r, SItype rprec, USItype n)` is the main function. It fills `r` with the `_BitInt` limb encoding of `10^n` and returns the number of low limbs that are known zeros.
- The function uses generated table data from `bitintpow10.h`, specifically `pow10_limbs` and `pow10_offs`, to avoid recomputing small powers of ten and to factor larger exponents.
- `__dpd_d2bbitint[1024]` maps a 10-bit DPD-encoded digit packet to the corresponding decimal value in the range `0..999`.
- `__dpd_b2dbitint[1000]` provides the inverse mapping from decimal triplets `0..999` to 10-bit DPD encodings.

## Control Flow
`__bid_pow10bitint` has a two-path structure:
1. Compute `rn`, the number of limbs available in the destination precision.
2. If `n <= 256`:
   - Derive `low_zeros` from how many full powers of `2^64` are implied by the decimal exponent.
   - Use `pow10_offs[n]` and `pow10_offs[n + 1]` to locate the precomputed limb slice in `pow10_limbs`.
   - Zero the guaranteed low limbs, copy the table slice into place, and zero any remaining higher limbs.
   - Return `low_zeros`.
3. If `n > 256`:
   - Split the exponent into `m = n / 256` and `n &= 255`.
   - Compute `low_zeros` as the combined zero-limb contribution of both factors.
   - Locate two precomputed factors in `pow10_limbs`: one for the coarse `256`-multiple component and one for the remainder.
   - Zero the guaranteed low limbs.
   - Call `__mulbitint3` to multiply the two table-sourced factors directly into the remaining destination window.
   - Return `low_zeros`.

Outside that function, the rest of the file is static data initialization for the DPD translation tables.

## Dependencies
- Direct includes: `soft-fp.h`, `bitint.h`, and generated table header `bitintpow10.h`.
- `__bid_pow10bitint` depends on:
  - `UBILtype`, `BIL_TYPE_SIZE`, `BITINT_END`, and endianness conventions from `bitint.h`
  - `pow10_limbs` and `pow10_offs` from `bitintpow10.h`
  - external multiplication helper `__mulbitint3`, declared in `bitint.h`
  - builtin memory routines `__builtin_memset` and `__builtin_memcpy`
- The DPD tables are compiled only when `ENABLE_DECIMAL_BID_FORMAT` is not defined, so decimal format configuration changes what data this file exports.

## Integration Points
- `__bid_pow10bitint` is an internal building block for decimal floating-point or `_BitInt` conversion paths that need exact powers of ten in limb-array form.
- The function integrates with `bitint.h`’s conversion helpers by providing exact decimal scaling values that can be multiplied or divided during float/decimal conversions.
- `__dpd_d2bbitint` and `__dpd_b2dbitint` are direct lookup resources for code handling DPD decimal encoding; the header aliases `__bid_pow10bitint` to `__dpd_pow10bitint` in non-BID builds so callers can use one logical interface.

## Risks
- The implementation assumes the generated `pow10_limbs`/`pow10_offs` tables are internally consistent; if offsets or slice lengths drift, the function will copy or multiply incorrect data without local validation.
- Limb-ordering macros are heavily preprocessor-driven. A wrong `__LIBGCC_BITINT_ORDER__` or limb-size configuration would silently scramble literal table interpretation.
- The `n <= 256` fast path and the split-factor slow path must stay mathematically aligned; inconsistencies would only show up for larger exponents.
- `rprec` must be large enough for the requested power-of-ten encoding semantics expected by callers. The function does not perform explicit range checking beyond deriving `rn` and trimming writes to that span.

## Test/Build Signals
- The file contains an explicit compile-time `#error Unsupported _BitInt limb size` for unsupported limb widths in this table-driven implementation.
- Build success also depends on the presence of generated `bitintpow10.h` data; missing or stale generated tables would break compilation or produce mismatched symbols.
- Useful runtime checks include:
  - verifying exact outputs for boundary exponents such as `0`, `64`, `256`, `257`, and `6111`
  - confirming returned `low_zeros` counts match the trailing zero-limb layout
  - round-tripping decimal triplets through `__dpd_b2dbitint` and `__dpd_d2bbitint`
  - comparing the direct-copy and multiply paths for overlapping exponents near the `256` threshold
