# Research: sources/gcc/libgcc/config/libbid/bid128_to_int64.c

## Purpose

This file implements BID128 to signed 64-bit integer conversion for the libbid runtime. It provides the 64-bit analog of the int32 conversion layer, with the same family of rounding modes but 19-digit range checks and 64-bit indefinite results.

## Important APIs/Data Structures

- `bid128_to_int64_rnint`: nearest-integer conversion to `SINT64`.
- `bid128_to_int64_xrnint`: nearest-integer conversion with inexact signaling on lossy cases.
- `bid128_to_int64_floor`, `bid128_to_int64_xfloor`: round-toward-negative-infinity variants.
- `bid128_to_int64_ceil`, `bid128_to_int64_xceil`: round-toward-positive-infinity variants.
- `bid128_to_int64_int`, `bid128_to_int64_xint`: truncation variants.
- `bid128_to_int64_rninta`, `bid128_to_int64_xrninta`: alternate nearest-mode variants.
- `UINT128`, `UINT256`, and `BID_UI64DOUBLE`: the same core working structures used for unpacking, digit estimation, reciprocal multiplication, and midpoint classification.
- Directly referenced support data includes `nr_digits`, `ten2k64`, `midpoint64`, `midpoint128`, `ten2mk128`, `ten2mk128trunc`, `shiftright128`, and `maskhigh128`.

## Control Flow

The file repeats one core conversion pattern across ten public entry points.

Each function:

1. Extracts sign, exponent, and coefficient from the BID128 operand.
2. Rejects NaNs and infinities by setting `INVALID_EXCEPTION` and returning the 64-bit indefinite value `0x8000000000000000ull`.
3. Treats non-canonical encodings as zero and returns zero for canonical zero.
4. Estimates the decimal digit count `q` from the coefficient bit width.
5. Computes the unbiased exponent and dispatches on `q + exp`.

The key range discriminator is broader than in the int32 file:

- If `q + exp > 19`, the result cannot fit in signed 64 bits after rounding.
- If `q + exp == 19`, the code performs special threshold checks against scaled forms of `2^63 +/- 1/2`.
- Otherwise the magnitude is small enough to continue into normal rounding or exact reconstruction.

One important file-specific detail is that the boundary path for `q + exp == 19` may temporarily modify `C1` while scaling the coefficient for comparison, then explicitly restores `C1` from the original input before continuing. That restoration step is visible in the common flow after the overflow checks.

For the rounding branch with negative exponents, the file uses the same pattern as the int32 converter:

- add a decimal half-unit to the coefficient,
- multiply by a rounded-up reciprocal power of ten,
- extract the shifted integer candidate `Cstar`,
- inspect the residual `fstar`,
- correct midpoint ties when the nearest-even family requires it.

If `exp == 0`, the coefficient fits exactly in the result. If `exp > 0`, the result is formed by multiplying the coefficient by `10^exp`, again in a range already proven safe.

The `x*` variants differ mainly in exception side effects. For example, when `q + exp < 0`, `bid128_to_int64_xrnint` explicitly sets `INEXACT_EXCEPTION` before returning zero. Similar inexact signaling appears after fractional rounding in other `x` routines.

## Dependencies

- `bid_internal.h` supplies all required types, constants, status flags, and helper macros.
- The code relies on libbid multiword arithmetic helpers including `__mul_64x64_to_128MACH`, `__mul_128x64_to_128`, and `__mul_128x128_to_256`.
- Function declarations and ABI shape come through `BID128_FUNCTION_ARG1_NORND_CUSTOMRESTYPE` and `BID_RETURN`.

## Integration Points

- This file is the signed 64-bit conversion endpoint for BID128 values inside libgcc/libbid.
- Other files can layer smaller signed integer conversions on top of these semantics, although this file itself does not define those wrappers.
- Exception propagation again flows through `*pfpsf`, so callers integrate through shared decimal status flags rather than checking return codes.

## Risks

- The `q + exp == 19` overflow boundary logic is easy to damage because it mixes scaling, sign-specific comparisons, and restoration of a temporarily modified coefficient.
- The arithmetic and exception logic is duplicated across many variants, creating maintenance risk if one variant is fixed without updating the others.
- The file uses dense constant-based comparisons for 64-bit limits; those constants are correct only if the surrounding digit-count and scaling logic remains aligned.
- Midpoint rounding correctness depends on several tables and shift counts remaining synchronized.

## Test/Build Signals

- The file defines ten separate public conversion entry points, matching the int32 converter’s rounding-mode coverage.
- The visible exception signals are `INVALID_EXCEPTION` and `INEXACT_EXCEPTION`; tests should assert both returned integers and flag behavior.
- Valuable regression cases include:
  - values near `INT64_MIN` and `INT64_MAX`,
  - values with 19 adjusted digits that barely fit or barely overflow after rounding,
  - exact integers with positive decimal exponents,
  - tiny magnitudes that collapse to zero only inexactly,
  - midpoint ties for nearest-mode variants,
  - consistency between plain and `x` variants.
