# Research: sources/gcc/libgcc/config/libbid/bid128_div.c

## Purpose
`bid128_div.c` implements BID decimal floating-point division routines centered on 128-bit results. The primary job is to divide decimal BID operands, preserve IEEE-style special-case behavior, normalize the quotient into a 34-digit BID128 coefficient/exponent pair, and apply the active decimal rounding and exception rules. The file also provides mixed-width entry points so BID64 and BID128 operands can participate in division while still producing BID128 results.

## Important APIs/Data Structures
- Public entry points:
  - `bid128_div(x, y)`: BID128 divided by BID128, returning BID128.
  - `bid128dq_div(x, y)`: BID64 divided by BID128, returning BID128.
  - `bid128qd_div(x, y)`: BID128 divided by BID64, returning BID128.
  - `bid128dd_div(x, y)`: BID64 divided by BID64, returning BID128.
- Core numeric containers:
  - `UINT128` holds coefficients, quotients, remainders, and final BID128 payloads.
  - `UINT256` holds scaled remainders and intermediate products used to generate quotient digits and rounding decisions.
  - `int_float` is used as a fast bit-level bridge from approximate binary magnitude to decimal-digit estimates.
- External tables declared in this file:
  - `convert_table`, `factors`, `packed_10000_zeros` support trailing-zero detection and exact-result normalization.
- External helper families referenced throughout:
  - Unpack/pack: `unpack_BID128_value`, `unpack_BID64`, `get_BID128`, `handle_UF_128_rem`.
  - Integer arithmetic: `__div_128_by_128`, `__div_256_by_128`, `__mul_128x128_to_256`, `__mul_128x128_low`, `__mul_128x128_high`, `__mul_64x128_short`, `__mul_64x64_to_128`, `__shr_128`, `__shr_128_long`.
  - Status/rounding support: `DFP_INIT_ROUNDMODE`, `DFP_RESTORE_ROUNDMODE`, `__set_status_flags`.
- Constant tables/macros heavily shape the algorithm:
  - `power10_table_128`, `power10_index_binexp_128`, `estimate_decimal_digits`, `reciprocals10_128`, `reciprocals10_64`, `recip_scale`, `short_recip_scale`.

## Control Flow
All division entry points follow the same broad structure, with mixed-width variants differing mainly in unpacking and exponent-bias adjustments.

1. Initialize decimal rounding mode bookkeeping with `DFP_INIT_ROUNDMODE`.
2. Unpack operands and classify them as finite, zero, infinity, or NaN.
3. Resolve special cases eagerly:
   - signaling/quiet NaNs propagate payloads and may raise `INVALID_EXCEPTION`;
   - infinity divided by infinity and zero divided by zero return NaN with invalid;
   - finite nonzero divided by zero returns signed infinity with `ZERO_DIVIDE_EXCEPTION`;
   - zero divided by finite nonzero returns signed zero with adjusted exponent;
   - finite divided by infinity returns signed zero.
4. For finite nonzero operands, compute `diff_expon = exponent_x - exponent_y + bias`.
5. If `CX < CY`, the code pre-scales the numerator using `power10_index_binexp_128` plus decimal-digit estimates, building a 256-bit scaled remainder-like quantity and reducing the exponent accordingly.
6. Otherwise divide `CX / CY` with `__div_128_by_128`:
   - if remainder is zero, pack the exact quotient immediately through `get_BID128`;
   - if remainder is nonzero, estimate the quotient digit count, scale remainder and quotient to target 34 digits, and continue.
7. Execute `__div_256_by_128` to generate additional quotient digits from the scaled remainder path.
8. If the remainder is zero and trailing zeros are not being preserved, try to compress the coefficient:
   - for short operands use `factors` to count removable powers of 2 and 5 exactly;
   - otherwise split the quotient into decimal blocks, use `convert_table` and `packed_10000_zeros` to count terminal zeros, then divide by powers of 10 via reciprocal multiplication.
9. If the remainder is nonzero, mark `INEXACT_EXCEPTION` and perform rounding:
   - for non-underflow exponents, compare `2*remainder` against divisor to implement round-to-nearest or directed rounding;
   - for underflowed exponents, delegate to `handle_UF_128_rem`, which applies subnormal packing and underflow/inexact signaling.
10. Re-pack with `get_BID128`, restore any saved binary exception flags when configured, restore the decimal rounding mode, and return.

The mixed-width functions are effectively clones of the BID128/BID128 routine with width conversion folded into the unpack phase. They reuse the same quotient generation, exactness trimming, and rounding logic rather than delegating through a shared internal helper.

## Dependencies
- Direct includes:
  - `bid_div_macros.h`
  - `<fenv.h>` when `UNCHANGED_BINARY_STATUS_FLAGS` is enabled.
- The implementation depends on libbid-wide macro infrastructure for:
  - alternate call conventions;
  - rounding-mode capture/restore;
  - exception-flag representation;
  - endian/word-layout conventions for BID encodings.
- It also relies on global tables and arithmetic helpers defined outside this source file. This file does not define the low-level multiply/divide primitives or decimal tables it uses.

## Integration Points
- Called by higher-level decimal runtime entry points that require IEEE 754 decimal division semantics for BID128 results.
- Shares packing/unpacking helpers and power-of-10 tables with the rest of the `libbid` arithmetic implementation, so any ABI or table-layout change in those common components affects this file directly.
- Exception reporting flows through `_IDEC_flags`/`pfpsf`, making this implementation part of libgcc’s decimal floating-point status propagation path.
- The mixed-width wrappers make this file an adapter layer between BID64 operand formats and BID128 result generation.

## Risks
- The file duplicates the same large division algorithm across several entry points. Functional fixes must be replicated consistently across variants or behavior will diverge by operand width combination.
- Correctness depends on subtle digit-estimation heuristics (`estimate_decimal_digits`, `power10_index_binexp_128`) and reciprocal-shift constants. A bad table entry or off-by-one comparison would silently corrupt scaling or trailing-zero stripping.
- Rounding logic is spread across pre-scaling, quotient generation, explicit midpoint checks, and `handle_UF_128_rem`, which makes underflow and directed-rounding regressions easy to introduce.
- Special-case branches interleave NaN canonicalization, infinity handling, and exponent rebiasing. These paths are brittle because small changes affect both payload propagation and status-flag behavior.
- The optional `UNCHANGED_BINARY_STATUS_FLAGS` path touches host `fenv` state. That creates platform-sensitive behavior and raises the chance of mismatches between decimal exception handling and ambient binary floating-point flags.

## Test/Build Signals
- Compile-time feature switches matter:
  - `SET_STATUS_FLAGS`
  - `UNCHANGED_BINARY_STATUS_FLAGS`
  - `LEAVE_TRAILING_ZEROS`
  - `IEEE_ROUND_NEAREST`
  - `IEEE_ROUND_NEAREST_TIES_AWAY`
- The presence of four public entry points in one file suggests tests should cover every width combination, not just `bid128_div`.
- High-value behavioral signals for testing:
  - NaN payload propagation and signaling NaN invalid exceptions;
  - division by zero, infinity cases, and signed zero results;
  - exact quotients that can be shortened by removing trailing decimal zeros;
  - inexact quotients near midpoint boundaries under all rounding modes;
  - tiny/subnormal results that should route through `handle_UF_128_rem`;
  - consistency between `bid128_div`, `bid128dq_div`, `bid128qd_div`, and `bid128dd_div`.
