# Research: sources/gcc/libgcc/config/libbid/bid_decimal_data.c

## Purpose
`bid_decimal_data.c` is the main numeric-constant repository for decimal rounding, reciprocal-based division by powers of ten, and exponent/digit estimation. It is the table backbone for fast `BID64`/`BID128` scaling and rounding code.

## Important APIs/Data Structures
- Rounding constants:
  - `UINT64 round_const_table[][19]`
  - `UINT128 round_const_table_128[][36]`
  - Rows are organized by rounding mode; columns are keyed by the number of discarded decimal digits.
- Reciprocal and scale tables:
  - `UINT128 reciprocals10_128[]`
  - `UINT64 reciprocals10_64[]`
  - `int recip_scale[]`
  - `int short_recip_scale[]`
- Estimation tables:
  - `int estimate_decimal_digits[129]`
  - `int estimate_bin_expon[]`
  - `UINT64 power10_index_binexp[]`
  - `UINT128 power10_index_binexp_128[]`
- Power tables:
  - `UINT128 power10_table_128[]`

These arrays encode the constants needed for fixed-precision decimal manipulations without repeated division or logarithm work at runtime.

## Control Flow
This file has no executable functions; the control flow is encoded in table selection:
1. A caller determines its rounding mode, operand width, and how many digits need to be removed.
2. It selects a rounding constant from `round_const_table` or `round_const_table_128`.
3. For scaling by powers of ten, callers select a reciprocal and its companion shift amount from `reciprocals10_*` and `*_scale`.
4. Estimation tables provide fast guesses for decimal digit counts or binary exponents before final correction.

The design is explicitly data-driven: the consuming code is simple only because this file stores large precomputed numeric state.

## Dependencies
- Includes `bid_internal.h` for `UINT64`, `UINT128`, and related declarations.
- No other local dependencies appear in this unit.

## Integration Points
- `bid_conf.h` aliases all major tables to exported `__bid_*` names.
- `bid_from_int.c` directly depends on the rounding ecosystem conceptually through `round64_2_18` and `round128_19_38`, which in turn rely on these tables.
- Arithmetic, quantization, and conversion code elsewhere in `libbid` likely uses the reciprocal and power tables to avoid slow generic division.

## Risks
- The file is dense with magic constants and parallel arrays. A mismatch between a reciprocal and its scale table would produce subtle numeric errors.
- Indexing contracts are implicit. Callers must know valid digit ranges (`19` for 64-bit tables, `36` for 128-bit tables) and the rounding-mode row order.
- Since there are no local checks, corruption will manifest only as wrong rounding, wrong exponent adjustment, or incorrect inexact handling in distant code.

## Test/Build Signals
- Build signal is minimal: the arrays must type-check and initialize cleanly.
- Strong runtime signals should include:
  - rounding-mode conformance tests for discarded-digit counts across all supported widths
  - edge tests near powers of ten
  - digit-count estimation tests that compare fast estimates against exact decimal lengths
  - reciprocal-path validation against slow reference division for representative exponents
