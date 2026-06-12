# Research: sources/gcc/libgcc/config/libbid/bid_div_macros.h

## Purpose
`bid_div_macros.h` implements the low-level multiword division primitives used by BID decimal division code, especially decimal128 paths. It provides inline helpers for dividing 128-bit by 128-bit and 256-bit by 128-bit values while returning quotient and remainder fragments suitable for higher-level decimal algorithms.

## Important APIs/Data Structures
- Inline helpers:
  - `__div_128_by_128(UINT128 *pCQ, UINT128 *pCR, UINT128 CX, UINT128 CY)`
  - `__div_256_by_128(UINT128 *pCQ, UINT256 *pCA4, UINT128 CY)`
- Compile-time algorithm split:
  - `#if DOUBLE_EXTENDED_ON`
  - `#else`
  The file contains two implementations: one using `BINARY80`/extended precision and one using `double`.
- Core structures and helper types:
  - `UINT128`, `UINT256`
  - `int_double`, `int_float`, `BINARY80`
- Consumed arithmetic macros from `bid_internal.h`:
  - `__mul_*`
  - `__sub_*`
  - `__add_*`
  - `__unsigned_compare_*`

## Control Flow
Both division helpers follow the same pattern:
1. Form a floating-point approximation of the quotient from the high limbs of dividend and divisor.
2. Convert that estimate into one or more large quotient chunks.
3. Multiply the chunk back by the divisor and subtract it from the dividend/remainder accumulator.
4. Correct the estimate by checking whether the subtraction undershot or overshot.
5. Emit the corrected quotient and leave the remainder in `pCR` or in the low words of `pCA4`.

Important branch structure:
- `__div_128_by_128` has a special path when the high word of the divisor is zero, including a simpler exact 64-bit divide when both operands fit.
- The non-extended implementation explicitly assumes quotient size bounds and uses staged `2^60` / `2^49` or `2^51` chunk extraction.
- `__div_256_by_128` assumes the quotient is at most 113 bits, matching the needs of BID128 division.

## Dependencies
- Includes `bid_internal.h`.
- Depends heavily on the word-size arithmetic helpers declared there.
- Precision behavior depends on whether `DOUBLE_EXTENDED_ON` is enabled and whether `BINARY80` support is meaningful on the target toolchain.

## Integration Points
- The in-file comment says the quotient bound is "as needed by BID128 divide routines", which makes decimal128 division the primary consumer.
- Higher-level decimal division code can use these helpers without re-implementing Knuth-style wide division.
- The `FENCE` macro exists but is effectively just defined as `__fence`; there is no further use in the visible code, so this header is primarily about arithmetic kernels rather than synchronization.

## Risks
- Correctness depends on floating-point quotient estimation plus correction. A precision-model change can break edge cases without changing the integer arithmetic macros.
- The two algorithm bodies are not identical; enabling `DOUBLE_EXTENDED_ON` changes both types and correction strategy.
- Several branches rely on quotient bound assumptions and on comments like "works for CX < 2^116 only" or "quotient is assumed to be at most 113 bits". If callers violate those contracts, results can be wrong silently.
- Because this is a header with inline code, any configuration drift affects every includer at compile time.

## Test/Build Signals
- Both compile variants should be built at least once: extended-precision and plain-double.
- Runtime validation should compare quotient/remainder pairs against a reference big-integer division implementation, with focus on:
  - divisors whose high word is zero vs non-zero
  - values near the documented quotient-size boundaries
  - cases that trigger correction steps after subtracting the approximate product
