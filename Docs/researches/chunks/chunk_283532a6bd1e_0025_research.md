# Chunk Research: chunk_283532a6bd1e_0025

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 143920-147382

## Scope

This chunk covers a dense conversion band in libbid's binary/decimal bridge. It begins inside the tail of `bid32_to_binary32` and then contains the complete visible bodies for:

- Decimal BID to binary floating conversions: `bid64_to_binary32`, `bid128_to_binary32`, `bid32_to_binary64`, `bid64_to_binary64`, `bid128_to_binary64`, optionally `bid32_to_binary80`, `bid64_to_binary80`, `bid128_to_binary80`, and `bid32_to_binary128`, `bid64_to_binary128`, `bid128_to_binary128`.
- Binary floating to decimal BID conversions: `binary32_to_bid32`, `binary64_to_bid32`, optionally `binary80_to_bid32`, `binary128_to_bid32`, `binary32_to_bid64`, `binary64_to_bid64`, optionally `binary80_to_bid64`, `binary128_to_bid64`, `binary32_to_bid128`, `binary64_to_bid128`, optionally `binary80_to_bid128`, and `binary128_to_bid128`.

The source uses conditional APIs: under `DECIMAL_CALL_BY_REFERENCE`, each function is a `void` routine receiving result and input pointers; otherwise the same symbol returns the target value directly and receives the input by value. Optional 80-bit conversion routines are compiled only under `__ENABLE_BINARY80__`.

## APIs

### BID to binary32

The chunk starts at line 143920 inside `bid32_to_binary32`; the visible portion clamps underflow-table exponent `e` to `-80`, chooses `breakpoints_binary32`, `exponents_binary32`, and either `multipliers1_binary32` or `multipliers2_binary32`, multiplies by a reciprocal table entry, applies subnormal compensation, rounds with `roundbound_128`, sets floating exceptions, and returns `return_binary32`.

`bid64_to_binary32` at lines 144000-144130 accepts a BID64 input and returns IEEE binary32. It unpacks with `unpack_bid64`, normalizes the 54-bit decimal coefficient to the common `2^112 <= c < 2^113` range by `sll128_short(..., 59)`, updates `k`, rejects trivial overflow at `e >= 39`, clamps trivial underflow to `e = -80`, performs table-driven reciprocal conversion, rounds to 24 binary significand bits, handles binary32 overflow at biased exponent `>= 255`, converts small results to subnormal exponent zero, and sets `INEXACT_EXCEPTION`/`UNDERFLOW_EXCEPTION` from low product words.

`bid128_to_binary32` at lines 144134-144258 is the BID128 variant of the same algorithm. Its input coefficient is already a `UINT128` from `unpack_bid128`, so there is no pre-shift in this function. It uses the same binary32 tables, overflow/underflow thresholds, reciprocal multiply, rounding, and packaging path as `bid64_to_binary32`.

### BID to binary64

`bid32_to_binary64` at lines 144262-144350 converts BID32 to binary64. It unpacks the BID32 coefficient into the high 64-bit half, shifts left by 31 more bits, sets `k += 89`, indexes binary64 tables at offset `+358`, and performs a 64-by-256-to-320 multiply through `__mul_64x256_to_320`. The 320-bit product is remapped into `z.w[1]..z.w[5]` so the common round/sticky test can inspect `z.w[4]` and `z.w[3]`. This narrow-input path does not include explicit overflow or underflow handling in the visible code, presumably because all BID32 finite values fit binary64's range after table selection.

`bid64_to_binary64` at lines 144354-144485 and `bid128_to_binary64` at lines 144489-144614 implement the larger-input variants. Both use `breakpoints_binary64`, `exponents_binary64`, `multipliers*_binary64` at offset `+358`, reject trivial overflow for `e >= 309`, clamp table underflow to `e = -358`, multiply with `__mul_128x256_to_384`, shift right on binary exponent underflow up to 55 bits, round to 53 binary significand bits, flag underflow for rounded minimal normal edge cases, reject final exponent `>= 2047`, remove the implicit bit for normal results, and package with `return_binary64`.

### BID to binary80

Under `__ENABLE_BINARY80__`, lines 144618-145025 define `bid32_to_binary80`, `bid64_to_binary80`, and `bid128_to_binary80`. These use binary80-specific tables at offset `+4985`, reject trivial overflow at `e >= 4933`, clamp underflow table exponent to `-4985`, and round a 64-bit explicit significand (`c_prov`) for the 80-bit format. The reciprocal multiplication is followed by a fixed 47-bit right shift to create the effective product alignment from word 4.

Subnormal handling differs from binary32/64: if `e_out < 1`, the code shifts a four-word product slice by up to 66 bits; for shifts of at least 64, it first rotates product words down (`z.w[1] = z.w[2]`, etc.) before the remaining `srl256`. The binary80 result keeps its integer bit in the significand, so normal packaging does not lop an implicit bit; instead, tiny results set `e_out = 0` if `c_prov < 1ull << 63`.

`bid128_to_binary80` has an extra rounded-underflow edge flag check when rounding produces `1ull << 63` with `e_out == 1`; `bid32_to_binary80` and `bid64_to_binary80` do not have that exact visible edge branch.

### BID to binary128

`bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128` at lines 145029-145446 convert BID formats to binary128. They use binary128 tables at offset `+5000`, reject `e >= 4933`, clamp `e <= -5000`, and round a 113-bit binary significand represented by `c_prov_hi` and `c_prov_lo`.

The functions arrange input coefficients so `(c * r) >> 254` can be implemented by an extra left shift of two bits and then lopping whole words from the 384-bit product. Underflow compensation can shift by up to 115 bits and includes a word movement when the shift is at least 64. Rounding increments `c_prov_lo`, carries into `c_prov_hi`, and if the carry creates `1ull << 49`, it resets to `1ull << 48` and increments `e_out`. Normal results lop the implicit high bit from `c_prov_hi`; subnormal/tiny results set `e_out = 0`.

`bid128_to_binary128` also flags an underflow edge when rounding into the minimal normal significand at `e_out == 1`, matching the more complete larger-input paths in this area.

### binary floating to BID32

`binary32_to_bid32`, `binary64_to_bid32`, optional `binary80_to_bid32`, and `binary128_to_bid32` at lines 145450-146068 convert binary inputs to BID32. All unpack the binary source with `unpack_binary*`, normalize the binary coefficient to a common 113-bit scale, and compensate `t` and `e` for the normalization.

Each routine rejects trivial decimal overflow for `e >= 211`, then checks exact cases that should be represented with decimal exponent zero. The exact-case path runs only when `e <= 0`; it computes `a = -(e + t)`. If `a <= 0`, the input is an integer after shifting by `-e`; if it fits in the BID32 7-digit coefficient range (`< 10000000`), the function returns `return_bid32(s, 101, coeff)`. If `0 < a <= 48`, it divides out powers of two, checks `coefflimits_bid32[a]`, multiplies by `power_five[a]`, and returns `return_bid32(s, 101 - a, coeff)`.

The main inexact path clamps `e <= -450` to `-450`, selects `breakpoints_bid32`, `exponents_bid32`, and `multipliers*_bid32`, multiplies with `__mul_128x256_to_384`, rounds against `roundbound_128`, corrects decade overflow from `10000000` down to `1000000` with `e_out++`, checks exponent overflow against `90 + 101`, and returns `return_bid32`.

The binary32 variant sets inexact/underflow after rounding; binary64/binary80/binary128 variants visibly test inexactness and tininess before rounding, as noted by comments. This ordering matters for IEEE tininess policy and may be a deliberate precision-dependent difference.

### binary floating to BID64

`binary32_to_bid64`, `binary64_to_bid64`, optional `binary80_to_bid64`, and `binary128_to_bid64` at lines 146072-146709 mirror the BID32 conversion but target BID64's 16-digit coefficient and biased exponent base 398. They reject trivial overflow at `e >= 1168`, use exact exponent-zero returns when the shifted coefficient is `< 10000000000000000ull`, and use `coefflimits_bid64[a]`.

Because BID64 tables use an effective shift of 312 bits but the code prefers lopping exactly 320 bits, the input coefficient is treated as already shifted left by eight extra places for reciprocal multiplication. Exact-case shifts add that offset: integer exact shifts use `8 - e`, fractional exact shifts use `8 + t`.

The main path clamps `e <= -1437`, selects `breakpoints_bid64`, `exponents_bid64`, and `multipliers*_bid64`, multiplies, rounds with `roundbound_128`, corrects decade overflow from `10000000000000000` down to `1000000000000000`, rejects `e_out > 369 + 398`, and returns `return_bid64`. The binary32 variant sets inexact/underflow after rounding; binary64/binary80/binary128 variants test tininess before rounding.

### binary floating to BID128

`binary32_to_bid128`, `binary64_to_bid128`, optional `binary80_to_bid128`, and `binary128_to_bid128` at lines 146713-147382 convert binary formats to BID128. They do not check overflow because BID128 is the largest decimal target in this library path. Each routine shifts the source coefficient to a "pure quad coefficient" position with an additional 15-bit reciprocal-multiply alignment, then handles exact exponent-zero cases using the BID128 coefficient maximum represented by high/low constants `542101086242752ull` and `4003012203950112768ull`.

For the general path, these functions do not use the simple `breakpoints_bid*` arrays. Instead they compute an estimated biased decimal exponent:

- `e_plus = e + 42152`
- `e_out = (((19728 * e_plus) + ((19779 * e_plus) >> 16)) >> 16) - 6512`

They then index a bipartite reciprocal table by `e_hi = (11232 - e_out) >> 7` and `e_lo = (11232 - e_out) & 127`, loading `innertable_sig[e_lo]` and `innertable_exp[e_lo]`. If `e_hi != 39`, they combine an outer entry with the inner entry using `__mul_256x256_to_512`, adjust exponent `f`, and use the high half of the 512-bit product plus one as the 256-bit reciprocal multiplier. After `__mul_128x256_to_384`, they shift by `e = -(241 + e + f)`, test whether the provisional significand is below `10^33`, optionally multiply by 10 and decrement `e_out`, and then round.

Rounding increments `c_prov_lo`, carries into `c_prov_hi`, and corrects decimal decade overflow when the coefficient reaches the BID128 34-digit bound (`542101086242752:4003012203950112768`) by replacing it with the 33-digit lower bound (`54210108624275:4089650035136921600`) and incrementing `e_out`. These routines only set `INEXACT_EXCEPTION`; they intentionally skip overflow and underflow checks in this chunk.

## Control Flow

The dominant control-flow template is:

1. Compile-time select call-by-reference or call-by-value signature.
2. If needed, load `rnd_mode` from `prnd_mode` for non-global rounding builds.
3. Unpack source format, with zero/inf/nan returns supplied as unpack macro callbacks.
4. Normalize coefficient and adjust exponent bookkeeping (`k`, `t`, and/or `e`).
5. Handle trivial overflow/underflow bounds where the target format cannot represent the value or where table ranges are deliberately clamped.
6. Select a reciprocal table entry using a breakpoint comparison.
7. Multiply coefficient by reciprocal table significand.
8. Apply subnormal or alignment shifts.
9. Round using `roundbound_128` indexed by rounding mode, sign, and provisional LSB.
10. Correct binade or decade carry, set exceptions, and package the target format.

The binary-to-BID128 family diverges at step 6 by using a bipartite reciprocal table (`innertable_*` plus `outertable_*`) rather than direct breakpoint/multiplier arrays. Exact exponent-zero fast paths also appear only in binary-to-BID conversions. Those fast paths return early before the reciprocal conversion and intentionally force BID exponent zero when the binary value is exactly representable in coefficient range.

NaN, infinity, and zero control flow is hidden in the `unpack_*` macros/functions passed callbacks such as `return_binary64_nan`, `return_bid32_inf`, and `return_bid128_zero`. Those callbacks can return from the enclosing conversion via macro expansion, so they are important cross-chunk control-flow dependencies.

## State And Side Effects

The conversion state is local except for floating-point status flag writes through `*pfpsf`. Visible mutable local state includes:

- `s`: sign bit forwarded to result packaging and used to choose directed-rounding boundaries.
- `e`: source exponent or table exponent, often clamped to keep reciprocal table access in range.
- `k`: binary exponent correction from decimal coefficient normalization in BID-to-binary paths.
- `t`: binary significand trailing/exponent adjustment used by binary-to-BID exact-case handling.
- `e_out`: biased destination exponent, sometimes incremented after breakpoint selection, binade carry, or decimal decade carry.
- `c`, `m_min`, `r`, `z`: multiprecision coefficient, breakpoint, reciprocal multiplier, and product scratch state.
- `c_prov`, `c_prov_hi`, `c_prov_lo`: provisional rounded significand words.

Exception side effects are direct writes to `*pfpsf` using `OVERFLOW_EXCEPTION`, `INEXACT_EXCEPTION`, and `UNDERFLOW_EXCEPTION`. Overflow paths always add inexact. Underflow is set either when a tiny inexact result remains subnormal after rounding or at special rounded-minimum-normal edges where tininess policy requires it. Exact fast paths return without setting inexact.

There is no heap allocation, no I/O, and no global table mutation in this chunk. However, the functions depend heavily on immutable global tables and on macro-generated return helpers that may write through the by-reference result pointer under `DECIMAL_CALL_BY_REFERENCE`.

## Dependencies

Key local types and arithmetic helpers:

- Multiprecision integer structs: `UINT128`, `UINT256`, `UINT384`, and `UINT512`.
- Shifts and comparisons: `sll128_short`, `srl128`, `srl128_short`, `srl256`, `le128`, and `lt128`.
- Multipliers: `__mul_64x256_to_320`, `__mul_128x256_to_384`, `__mul_128x128_low`, `__mul_256x256_to_512`, and `__mul_10x256_to_256`.

Unpack and return helpers:

- BID unpackers: `unpack_bid32`, `unpack_bid64`, `unpack_bid128`.
- Binary unpackers: `unpack_binary32`, `unpack_binary64`, optional `unpack_binary80`, and `unpack_binary128`.
- Binary return helpers: `return_binary32`, `return_binary64`, `return_binary80`, `return_binary128`, plus `_zero`, `_inf`, `_nan`, and `_ovf` variants.
- BID return helpers: `return_bid32`, `return_bid64`, `return_bid128`, plus `_zero`, `_inf`, `_nan`, and `_ovf` variants.

Tables and constants:

- BID-to-binary tables: `breakpoints_binary32/64/80/128`, `exponents_binary32/64/80/128`, and `multipliers1_*`/`multipliers2_*`.
- Binary-to-BID direct tables: `breakpoints_bid32/64`, `exponents_bid32/64`, and `multipliers1_bid32/64`/`multipliers2_bid32/64`.
- Exact-case tables: `coefflimits_bid32`, `coefflimits_bid64`, `coefflimits_bid128`, and `power_five`.
- Rounding table: `roundbound_128`.
- BID128 bipartite reciprocal tables: `innertable_sig`, `innertable_exp`, `outertable_sig`, and `outertable_exp`.

Compile-time configuration dependencies include `DECIMAL_CALL_BY_REFERENCE`, `DECIMAL_GLOBAL_ROUNDING`, `__ENABLE_BINARY80__`, `_RND_MODE_PARAM`, `_EXC_FLAGS_PARAM`, `_EXC_MASKS_PARAM`, `_EXC_INFO_PARAM`, and `_IDEC_round`.

## Risks And Edge Cases

- The chunk begins mid-function. Lines 143920-143995 are only the tail of `bid32_to_binary32`; its signature, local declarations, unpacking, and initial overflow check are outside this chunk.
- Many `__mul_128x256_to_384 (z, c, r)` calls visibly lack a semicolon before the next statement. This is almost certainly a macro whose expansion includes required syntax or deliberately expects statement continuation, but it is a readability and maintenance hazard.
- Rounding and tininess tests are not identical across source widths. For example, binary32-to-BID32 and binary32-to-BID64 flag inexact/underflow after rounding, while wider binary-to-BID32/64 variants test tininess before rounding. Any change here risks subtle IEEE exception differences.
- Table offsets must match clamp ranges exactly: binary32 uses `+80`, binary64 `+358`, binary80 `+4985`, binary128 `+5000`, BID32 `+450`, and BID64 `+1437`. Off-by-one errors would become out-of-bounds table reads or wrong exponent estimates.
- The binary-to-BID128 path has a visible comment at line 147331 noting that the author wanted an exhaustive check that `t.w[4] + 1` does not overflow when building the reciprocal multiplier. This is an explicit unresolved arithmetic-safety concern in the source.
- Several paths use large decimal boundary constants split into high/low words. These constants encode coefficient limits and powers of ten; they are not self-documenting and are easy to corrupt in mechanical edits.
- Optional binary80 functions are guarded by `__ENABLE_BINARY80__`, so callers and tests must account for builds where these APIs do not exist.
- The by-reference ABI likely relies on return helper macros writing `*pres` and returning from `void` functions. Misunderstanding those helpers would make these functions appear to return values from `void` contexts.
- Exact fast paths only cover `a <= 48`, based on comments about `5^49 > 10^34`. That bound is shared across BID32, BID64, and BID128 exact-case checks and depends on surrounding table definitions.

## Unresolved Cross-Chunk References

- The opening part of `bid32_to_binary32` before line 143920 is outside this chunk. The prior chunk should document its signature, unpacking, coefficient normalization, and overflow handling.
- Definitions of all `unpack_*` and `return_*` helpers are outside this chunk. They control NaN payload handling, signed zero behavior, infinity behavior, by-reference result assignment, and masked exception behavior.
- The reciprocal table definitions immediately preceding this code are outside this range. Correctness depends on those generated constants matching the threshold comments and clamp offsets used here.
- The exact semantics of `_RND_MODE_PARAM`, `_EXC_FLAGS_PARAM`, exception masks, and `_EXC_INFO_PARAM` are not visible here; this chunk only shows direct `*pfpsf` flag mutation.
- The continuation after line 147382 is outside this chunk. `binary128_to_bid128` ends exactly at line 147382, so subsequent code likely begins the next conversion section or file tail and should be handled by the next chunk.
