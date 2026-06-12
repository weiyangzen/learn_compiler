# Research: sources/gcc/libgcc/soft-fp/bitint.h

## Purpose
`bitint.h` is a private support header for libgcc `soft-fp` code that manipulates `_BitInt` values as limb arrays. It does three main jobs: select a limb type/layout from target macros, provide small inline helpers for precision reduction and two's-complement negation, and package common conversion logic between floating-point intermediates and `_BitInt` limb storage through the large `FP_TO_BITINT` and `FP_FROM_BITINT` macros.

## Important APIs/Data Structures
- Feature gate: the bulk of the header is active only when `__BITINT_MAXWIDTH__` is defined, so the file is meant for toolchains with `_BitInt` support enabled.
- `BIL_UNITS_PER_WORD`, `BIL_TYPE_SIZE`, `BILtype`, and `UBILtype` define the limb granularity and signed/unsigned limb types. Selection depends on `__LIBGCC_BITINT_LIMB_WIDTH__` and falls back through DI/SI/HI/QI widths.
- `bitint_reduce_prec(const UBILtype **p, SItype prec)` trims leading zero limbs for unsigned values and leading sign-extension limbs for signed values, potentially advancing the input pointer toward the first significant limb.
- `BITINT_INC` and `BITINT_END(be, le)` abstract limb traversal direction and endpoint indexing across big-endian and little-endian `_BitInt` limb orderings.
- `bitint_negate(UBILtype *d, const UBILtype *s, SItype n)` computes a two's-complement negation from source limbs into destination limbs using `__builtin_add_overflow`.
- `FP_TO_BITINT(...)` is a macro template for the final stage of float-to-`_BitInt` conversion helpers. It handles overflow saturation, left shifting, sign extension, and limb writes.
- `FP_FROM_BITINT(...)` is the inverse macro template used at the start of `_BitInt`-to-float conversion helpers. It reduces precision, extracts a bounded integer payload `iv`, computes an exponent shift, and folds discarded low bits into a sticky-bit style least-significant-bit increment.
- Declared external helpers:
  - `__mulbitint3`
  - `__divmodbitint4`
  - `__bid_pow10bitint` / `__dpd_pow10bitint`
  - Decimal conversion tables `__dpd_d2bbitint` and `__dpd_b2dbitint` when BID decimal format is not enabled.

## Control Flow
The header contains several distinct logic regions:

`bitint_reduce_prec`:
1. Interpret negative `prec` as signed precision and positive `prec` as unsigned precision.
2. Locate the most significant limb according to configured limb order.
3. For signed values, detect whether the sign bit implies sign-extension trimming; if so, advance across all-ones limbs while shrinking precision.
4. For unsigned values, mask partial high limbs and trim leading zero limbs while shrinking precision.
5. Return the reduced precision, with special sentinel-style outcomes such as `1` or `-2` for degenerate narrow values.

`bitint_negate`:
1. Start carry-in at one.
2. Walk limb-by-limb from least-significant to most-significant according to `BITINT_INC`.
3. Bitwise invert each source limb and add the carry using overflow detection.
4. Store the resulting limb and continue until all limbs are processed.

`FP_TO_BITINT`:
1. If `ovf` is true, fill the result with min/max/zero style saturation based on the sign/value bits in `rv`.
2. Otherwise compute whole-limb and intra-limb shifts from `shift`.
3. Zero any guaranteed low limbs, write shifted payload limbs, then extend remaining limbs with sign bits or zeroes.
4. Respect absolute requested precision `arprec` so the result is truncated to the target `_BitInt` width.

`FP_FROM_BITINT`:
1. Call `bitint_reduce_prec` to ignore redundant leading limbs.
2. Determine the number of active limbs and inspect the current most-significant limb.
3. Extract enough high-order bits into `iv` to satisfy the chosen integer carrier width `DI`.
4. Accumulate any discarded bits into `shift` and set the low bit of `iv` when any lower discarded content was non-zero, preserving rounding information for later float conversion.

## Dependencies
- The header expects fundamental libgcc scalar typedefs such as `DItype`, `SItype`, `HItype`, `QItype`, and their unsigned forms to be available through prior includes, typically from `soft-fp.h`.
- It relies on target configuration macros:
  - `__BITINT_MAXWIDTH__`
  - `__LIBGCC_BITINT_LIMB_WIDTH__`
  - `__LIBGCC_BITINT_ORDER__`
  - `__ORDER_BIG_ENDIAN__`
  - `__CHAR_BIT__`
- Builtins used directly include `__builtin_add_overflow`, `__builtin_memset`, `__builtin_clzll`, and `__builtin_memcpy` through the macro bodies.
- Conversion macro users are expected to supply integer carrier types via the `DI` parameter and external arithmetic helpers such as `__mulbitint3` and `__divmodbitint4`.

## Integration Points
- This header is a shared contract for multiple `_BitInt` conversion/runtime sources in `soft-fp`, not a standalone translation unit.
- The `FP_TO_BITINT` and `FP_FROM_BITINT` macros are integration seams between generic floating-point decode/encode logic and the limb-array representation of `_BitInt`.
- `__bid_pow10bitint` and the DPD tables connect the header to decimal floating-point conversion code paths that need powers of ten and DPD digit translation.
- Endianness abstraction via `BITINT_INC` and `BITINT_END` lets the same higher-level algorithms operate across targets with different limb ordering conventions.

## Risks
- The header encodes a large amount of behavior in macros, so type mismatches or unexpected side effects in macro arguments could be difficult to debug.
- Precision handling is subtle: positive and negative `prec` values have different meanings, and helper return values like `-2` are non-obvious sentinel conventions that callers must interpret correctly.
- Several paths assume limb sizes that fit the `__builtin_clzll`-based bit counting logic; portability depends on the defined `BIL_TYPE_SIZE` cases and the surrounding target assumptions remaining valid.
- Endianness-sensitive pointer/index arithmetic is easy to break if callers violate the documented expectation about whether pointers refer to least- or most-significant limbs.

## Test/Build Signals
- Compile-time signals include the explicit `#error Unsupported _BitInt limb size` branch in configurations other than 32- or 64-bit limbs for some table logic.
- The heavy use of `static inline __always_inline__` indicates these helpers are intended to disappear into callers; warnings or codegen regressions here would likely show up in dependent conversion objects rather than this header itself.
- High-value tests would cover:
  - signed vs. unsigned precision reduction
  - big-endian vs. little-endian limb ordering
  - negative value negation across carry chains
  - overflow saturation in `FP_TO_BITINT`
  - sticky-bit preservation in `FP_FROM_BITINT`
