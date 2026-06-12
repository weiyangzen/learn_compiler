# Research: sources/gcc/libgcc/config/libbid/bid128_to_int32.c

## Purpose

This file implements decimal BID128 to signed 32-bit integer conversion routines for several rounding modes. It is the main conversion layer for `int` results in the libbid runtime, handling special encodings, range checks around the 32-bit boundaries, midpoint-aware rounding, and exception flag updates.

## Important APIs/Data Structures

- `bid128_to_int32_rnint`: converts to `int` using round-to-nearest integer behavior.
- `bid128_to_int32_xrnint`: same conversion family, but the `x` variant additionally marks inexact cases through `*pfpsf`.
- `bid128_to_int32_floor`, `bid128_to_int32_xfloor`: downward rounding variants.
- `bid128_to_int32_ceil`, `bid128_to_int32_xceil`: upward rounding variants.
- `bid128_to_int32_int`, `bid128_to_int32_xint`: truncation-style variants.
- `bid128_to_int32_rninta`, `bid128_to_int32_xrninta`: nearest variants using the alternate midpoint policy used by libbid’s `rninta` naming.
- `UINT128` and `UINT256`: used for unpacked coefficients, scaled thresholds, and high-precision intermediate products during decimal digit removal and midpoint detection.
- `BID_UI64DOUBLE`: used to estimate the bit length of the coefficient by inspecting the exponent field of an exact `double` conversion.
- Shared tables/macros referenced directly in this file include `MASK_SIGN`, `MASK_EXP`, `MASK_COEFF`, `MASK_SPECIAL`, `MASK_NAN`, `MASK_SNAN`, `INVALID_EXCEPTION`, `INEXACT_EXCEPTION`, `nr_digits`, `ten2k64`, `ten2k128`, `midpoint64`, `midpoint128`, `ten2mk128`, `ten2mk128trunc`, `shiftright128`, `maskhigh128`, and the multiword multiply helpers.

## Control Flow

The file is organized as a series of standalone conversion entry points, one per rounding mode. The high-level structure is heavily repeated across the functions.

Each routine starts by unpacking the BID128 payload into sign, biased exponent, and coefficient words. It then handles special encodings first:

- NaNs and infinities set `INVALID_EXCEPTION` and return the signed-32-bit indefinite value `0x80000000`.
- Non-canonical encodings are treated as zero.
- Canonical zero returns zero immediately.

For finite nonzero inputs, the conversion logic estimates the decimal digit count `q` from the coefficient bit length, then computes the unbiased decimal exponent `exp = (x_exp >> 49) - 6176`. The pair `q + exp` drives almost all later control flow:

- If `q + exp > 10`, the value is definitely outside the signed 32-bit range after rounding, so the function raises invalid and returns the indefinite result.
- If `q + exp == 10`, the file performs sign-sensitive boundary checks against scaled constants representing `2^31 +/- 1/2`. These branches are the “may or may not fit” cases and are resolved before general rounding.
- If `q + exp < 0`, the magnitude is below 1, so integer conversion returns zero in the non-`x` nearest variant and zero plus inexact signaling in the `x` variants.
- If `q + exp == 0`, the file compares the coefficient against midpoint tables to decide between 0 and `+/-1`.
- Otherwise the result magnitude is at least 1 and small enough to fit, so the routine either:
  - rounds by chopping decimal digits when `exp < 0`, or
  - returns an exact coefficient or coefficient times a power of ten when `exp >= 0`.

The rounding path for negative exponents is the densest part of the file. It adds a decimal half-unit to the coefficient, multiplies by an approximation to `10^-x`, shifts the high product into `Cstar`, and inspects the residual `fstar` to detect midpoint cases. For the nearest-even style path, midpoint detection can decrement an odd `Cstar` so that ties land on even integers.

The `x*` variants mirror the same numeric decisions but also set `INEXACT_EXCEPTION` whenever fractional digits are discarded or sub-unit nonzero inputs collapse to zero or `+/-1`.

## Dependencies

- `bid_internal.h` is the only include and supplies all types, masks, tables, exception flags, and helper macros used by the conversion routines.
- Multiword arithmetic helpers such as `__mul_64x64_to_128MACH`, `__mul_128x64_to_128`, and `__mul_128x128_to_256` are required for threshold scaling and decimal reciprocal multiplication.
- The file depends on the libbid calling/return macros such as `BID128_FUNCTION_ARG1_NORND_CUSTOMRESTYPE` and `BID_RETURN`.

## Integration Points

- This file is part of libgcc’s decimal BID runtime and provides helper entry points that compiler-emitted decimal conversions can call when a BID128 value must become a native signed 32-bit integer.
- The smaller signed conversion file `bid128_to_int8.c` delegates its generated wrappers to the functions in this file, so behavior here defines int8 overflow and rounding semantics indirectly.
- Exception signaling is integrated through the shared floating-point status flag word `*pfpsf` rather than by separate error returns.

## Risks

- The boundary logic around `q + exp == 10` is subtle and sign-dependent. Small threshold mistakes would mis-handle values near `INT_MIN` and `INT_MAX`.
- The midpoint correction logic relies on reciprocal tables, shifts, and residual comparisons. Any off-by-one change there can silently break tie handling.
- Function bodies are largely duplicated across rounding modes, which raises the risk of inconsistent fixes or refactors.
- The file intentionally treats non-canonical encodings as zero. A caller expecting stricter invalid handling would not get it from these paths.

## Test/Build Signals

- The file contains ten conversion entry points, so tests should cover all named variants rather than assuming one implementation is shared centrally.
- High-value test cases are:
  - NaN, sNaN, and infinities.
  - Non-canonical payloads and encoded zero.
  - Values just below, at, and just above `INT_MIN`/`INT_MAX` rounding boundaries.
  - Exact integers versus fractional inputs with discarded digits.
  - Midpoint cases such as `n + 0.5` and `n - 0.5` under the nearest variants.
  - Differences between plain and `x` variants in `INEXACT_EXCEPTION` signaling.
