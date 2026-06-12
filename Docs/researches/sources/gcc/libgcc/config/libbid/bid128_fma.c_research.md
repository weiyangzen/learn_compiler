# Research: sources/gcc/libgcc/config/libbid/bid128_fma.c

## Purpose
`bid128_fma.c` implements fused multiply-add for BID decimal floating-point values, with `x * y + z` computed under a single final rounding step where possible. The file contains the main BID128 FMA engine, helper routines for large-integer addition/subtraction and rounding correction, and a large family of wrapper entry points covering BID64/BID128 operand mixes and BID64 result narrowing.

## Important APIs/Data Structures
- Internal helpers defined in this file:
  - `rounding_correction(...)`: adjusts a result that was initially rounded-to-nearest so it conforms to directed or ties-away modes and handles overflow/underflow boundary cases.
  - `add256(...)` / `sub256(...)`: exact 256-bit unsigned add/subtract helpers for aligned significands.
  - `nr_digits256(...)`: decimal digit count for a 256-bit intermediate.
  - `add_and_round(...)`: aligns `z` against the product, combines/subtracts significands, rounds to BID128 precision, and manages underflow/double-rounding hazards.
  - `bid128_ext_fma(...)`: the real FMA engine used by the public wrappers.
- Public entry points defined here:
  - `bid128_fma`
  - mixed BID64/BID128 BID128-result wrappers such as `bid128ddd_fma`, `bid128ddq_fma`, `bid128dqd_fma`, `bid128dqq_fma`, `bid128qdd_fma`, `bid128qdq_fma`, `bid128qqd_fma`
  - BID64-result wrapper family including `bid64qqq_fma` and mixed forms that convert inputs/results around the BID128 core.
- Core data structures:
  - `UINT128`, `UINT192`, `UINT256` hold coefficients and exact/rounded intermediate values.
  - `BID_UI64DOUBLE` is used to infer bit lengths from IEEE binary doubles for decimal-digit estimation.
- Key shared tables/helpers consumed from elsewhere:
  - digit and threshold tables: `nr_digits`, `ten2k64`, `ten2k128`, `ten2k256`, `midpoint64`, `midpoint128`
  - rounding helpers: `round64_2_18`, `round128_19_38`, `round192_39_57`, `round256_58_76`
  - conversion helpers: `bid64_to_bid128`, `bid128_to_bid64`
  - status/packing macros: `MASK_*`, `P34`, `expmin`, `expmax`, `BID_SWAP128`, `BID_RETURN`

## Control Flow
The file is organized around `bid128_ext_fma`, with wrappers mostly handling calling convention and format conversion.

1. `bid128_fma` and the mixed-width BID128-result wrappers normalize their inputs to BID128 form when needed and then call `bid128_ext_fma`.
2. `bid128_ext_fma` starts by byte/word swapping via `BID_SWAP128`, then classifies NaNs, infinities, zeros, and non-canonical encodings.
3. Special cases are resolved first:
   - NaNs are canonicalized, signaling NaNs raise invalid, and payload precedence is handled explicitly.
   - invalid combinations like `inf * 0 + finite` or opposite-signed infinities return indefinite NaN.
   - pure-zero combinations choose preferred exponent and signed zero according to rounding mode.
4. For finite nonzero operands, the function determines decimal digit counts `q1`, `q2`, `q3` by estimating bit lengths and consulting `nr_digits` thresholds.
5. It computes the exact product coefficient `C4 = C1 * C2`, choosing 64-, 128-, 192-, or 256-bit multiplication paths depending on `q1 + q2`, and derives `q4`, the product’s decimal digit count.
6. Two major paths then split:
   - If `z == 0`, the code rounds/scales the product directly into BID128 precision, with explicit overflow and underflow handling and careful midpoint tracking.
   - If `z != 0`, the code aligns the addend and product exponents and eventually calls `add_and_round(...)` to scale, add/subtract, round, and normalize the fused result.
7. `add_and_round(...)`:
   - scales `z`’s coefficient by powers of 10 to align with the product;
   - performs exact 256-bit add/subtract depending on signs;
   - counts digits with `nr_digits256`;
   - rounds to 34 digits using `round128_19_38`, `round192_39_57`, or `round256_58_76`;
   - applies tininess checks, bounded-exponent correction, and double-rounding avoidance before returning the packed BID128 result.
8. For non-nearest rounding modes, `rounding_correction(...)` converts from the RN-produced intermediate to the final requested mode while also mapping exponent overflow to infinity or max finite as appropriate.
9. The BID64-result family uses the BID128 engine first, then either:
   - directly converts special values or directed-rounding cases to BID64; or
   - performs an additional carefully managed rounding-to-16-digits path, tracking midpoint and underflow signals to avoid incorrect double rounding.

The notable design point is that almost all semantic complexity is centralized inside `bid128_ext_fma` plus `add_and_round`, while wrappers mainly convert operand widths and reuse the same midpoint/inexact bookkeeping.

## Dependencies
- Direct include:
  - `bid_internal.h`
- The file depends on large portions of the shared libbid runtime:
  - canonical BID masks and exponent constants;
  - low-level multiword multiplication utilities;
  - decimal digit and power-of-10 tables;
  - rounding helper routines for 64/128/192/256-bit intermediates;
  - conversion helpers between BID64 and BID128.
- It is also tightly coupled to compile-time configuration around by-value/by-reference calling conventions and global-vs-passed rounding mode state.

## Integration Points
- Serves as the central decimal fused multiply-add implementation for BID128 in libgcc/libbid.
- Mixed-width wrappers make this file the integration hub between BID64 front-end APIs and the BID128 arithmetic core.
- `bid64qqq_fma` and related BID64-returning wrappers depend on this file not just for arithmetic but for preserving midpoint/inexact metadata needed for safe second-stage rounding.
- Exception flag mutation through `pfpsf` ties the file into the broader decimal status-flag model used across libbid.

## Risks
- The file is very large and mixes core arithmetic, special-case semantics, mixed-width wrappers, and secondary BID64 rounding logic. That breadth increases maintenance risk and makes local changes hard to reason about globally.
- Correctness depends on explicit midpoint/inexact state threading (`is_midpoint_*`, `is_inexact_*`) across multiple rounding stages. Any missed state update can introduce latent double-rounding bugs.
- There is substantial wrapper duplication for operand-width permutations. API parity bugs are possible if one wrapper’s conversion path or status propagation diverges from the others.
- Non-canonical operand handling is encoded inline rather than funneled through a single helper, so canonicalization rules may drift if updated elsewhere in the library.
- Overflow/underflow behavior is distributed across direct checks, `add_and_round`, `rounding_correction`, and BID64 narrowing logic. Boundary-condition regressions are likely if only one stage is modified.

## Test/Build Signals
- Build-time configuration affects both ABI and behavior:
  - `DECIMAL_CALL_BY_REFERENCE`
  - `DECIMAL_GLOBAL_ROUNDING`
  - status/exception macro paths in `bid_internal.h`
- High-value test signals:
  - NaN precedence, signaling NaN invalid exceptions, and payload quieting;
  - invalid `inf * 0 + z` and opposite-signed infinite cancellation cases;
  - zero-sign selection when product and addend cancel exactly;
  - large products spanning 64/128/192/256-bit intermediate thresholds;
  - cases where `z` alignment requires large power-of-10 scaling before add/subtract;
  - midpoint cases under RN, ties-away, up, down, and toward-zero;
  - overflow and subnormal underflow near exponent bounds;
  - consistency between `bid128_fma` and each mixed-width wrapper;
  - BID64 wrapper cases that would expose double-rounding mistakes if the BID128-to-BID64 narrowing path is wrong.
