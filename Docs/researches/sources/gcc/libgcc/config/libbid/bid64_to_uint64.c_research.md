# Research: sources/gcc/libgcc/config/libbid/bid64_to_uint64.c

## Purpose
This file implements BID64-to-unsigned-64-bit conversion for libbid across the full set of ten rounding/status variants. It is the widest unsigned integer target in this subset and mirrors the signed-64 and unsigned-32 converters with wider overflow thresholds and occasional 128-by-64 scaling for 20-digit boundary checks.

## Important APIs and Data Structures
- Public entry points are:
  - `bid64_to_uint64_rnint`, `xrnint`
  - `bid64_to_uint64_floor`, `xfloor`
  - `bid64_to_uint64_ceil`, `xceil`
  - `bid64_to_uint64_int`, `xint`
  - `bid64_to_uint64_rninta`, `xrninta`
- Core state uses `UINT64 x`, `x_sign`, `x_exp`, `C1`, `q`, and `exp`.
- `BID_UI64DOUBLE` plus `nr_digits` computes decimal digit count from the significand.
- `UINT128 C`, `P128`, and `fstar` support wide bound checks and reciprocal-multiplication rounding.
- Shared lookup tables include `ten2k64`, `ten2k128`, `ten2mk64`, `ten2mk128trunc`, `midpoint64`, `maskhigh128`, `shiftright128`, and `onehalf128`.
- Invalid conversion returns `0x8000000000000000ull`, the unsigned-64 indefinite sentinel.

## Control Flow
- Special values (NaN/infinity) immediately raise `INVALID_EXCEPTION` and return the sentinel.
- BID64 unpacking and non-canonical normalization match the sibling conversion files.
- Zero exits early.
- The primary range classifier is `q + exp`, with 20 as the critical decimal-digit threshold for unsigned 64-bit results.
- Boundary checks differ by mode:
  - nearest-even and ties-away compare against `2^64 - 1/2`;
  - `floor`/`xfloor` and `int`/`xint` require `< 2^64`;
  - `ceil`/`xceil` require `<= 2^64 - 1`.
- For `q + exp == 20`, the file uses either `__mul_128x64_to_128` with `ten2k128[0]` when `q == 1`, or `__mul_64x64_to_128MACH` otherwise, because the scaled comparison can exceed 64-bit range.
- Negative values are invalid for all meaningful unsigned integer results except sub-unit fractions in nearest modes that round to zero.
- Fractional reduction (`exp < 0`) again uses reciprocal multiplication by `ten2mk64`, right shifts by `shiftright128`, and mode-specific postprocessing:
  - nearest-even fixes midpoint results back to even;
  - floor/int truncate toward zero for non-negative inputs;
  - ceil increments on discarded non-zero fraction;
  - ties-away rounds midpoint cases away from zero.
- `x*` variants set `INEXACT_EXCEPTION` whenever information is discarded or the result is not exact.
- Exact cases with `exp == 0` or positive scaling through `ten2k64[exp]` return directly after range validation.

## Dependencies
- Direct include: `bid_internal.h`.
- Macro/constants: `MASK_NAN`, `MASK_INF`, `MASK_SIGN`, `MASK_STEERING_BITS`, `MASK_BINARY_EXPONENT1/2`, `MASK_BINARY_SIG1/2`, `MASK_BINARY_OR2`, `DECIMAL_CALL_BY_REFERENCE`, `BID_RETURN`.
- Arithmetic helpers: `__mul_64x64_to_128MACH`, `__mul_128x64_to_128`.
- Shared libbid tables: `nr_digits`, `ten2k64`, `ten2k128`, `ten2mk64`, `ten2mk128trunc`, `midpoint64`, `maskhigh128`, `shiftright128`, `onehalf128`.

## Integration Points
- This is the top-level unsigned integer converter for BID64 within the examined subset.
- It shares status-flag integration with the broader libbid runtime through `*pfpsf`.
- Its behavior defines what callers see when converting large decimal operands to machine-sized unsigned integers in libgcc decimal support.
- The file closely parallels `bid64_to_uint32.c`, making it part of an intentionally systematic family of conversion units.

## Risks
- The code relies on many hard-coded hexadecimal boundary constants such as `0x9fffffffffffffffb`, `0xa0000000000000000`, and `0x9fffffffffffffff6`; mistakes here would only appear on rare edge inputs.
- The invalid sentinel equals `2^63`, which is a valid `uint64_t` result, so exception flags are necessary for disambiguation.
- As in sibling files, ten largely duplicated implementations increase maintenance risk and encourage accidental drift between `x*` and non-`x` variants.
- `q == 1` has special overflow-check machinery using `ten2k128`; this single-case split is easy to overlook during refactors.

## Test and Build Signals
- No file-local tests are present.
- Build integration is clear from the dependency on libbid-wide tables and multiplication helpers in `bid_internal.h`.
- Critical regression targets include:
  - NaN/infinity invalid handling;
  - non-canonical zero handling;
  - values around `0`, `0.5`, `2^64 - 1`, `2^64 - 1/2`, and `2^64`;
  - the special `q == 1` 20-digit boundary path;
  - behavioral differences among nearest-even, ties-away, floor, ceil, and truncation;
  - inexact-flag behavior in all `x*` variants.
