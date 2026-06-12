# Chunk Research: chunk_b701a4aacb59_0003

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 11304-23593

## Scope

This chunk is inside the `#if __ENABLE_BINARY80__` data region for binary80 conversion support. It begins in the middle of `static const UINT128 breakpoints_binary80[]`, continues through the end of that breakpoint table, and then covers the first large prefix of `static const int exponents_binary80[]`.

The visible code is generated lookup data, not executable conversion logic. The surrounding file later consumes these tables in the BID decimal-to-binary80 conversion entry points. This chunk therefore defines part of the numerical contract used by those APIs rather than introducing callable functions itself.

## APIs And Entry Points

No public functions or macros are defined in this line range.

The visible internal data objects are:

- `breakpoints_binary80[]`: a `static const UINT128` table. The chunk starts at line 11304 inside this array and reaches its closing brace at line 15237. Each entry is a two-word `UINT128` initializer.
- `exponents_binary80[]`: a `static const int` table beginning at line 15239. The chunk covers its initial value `-65` and the increasing integer sequence through line 23593, where the visible value is `27686`. The table continues after this chunk and closes later, before `multipliers1_binary80[]`.

The later binary80 conversion APIs that use these objects are outside this chunk but visible in the same file:

- `bid32_to_binary80`
- `bid64_to_binary80`
- `bid128_to_binary80`

These functions index the tables as `(breakpoints_binary80 + 4985)[e]` and `(exponents_binary80 + 4985)[e]` after clamping or rejecting the decimal exponent `e`.

## Control Flow

There is no runtime control flow in this chunk. Control flow is implicit in table selection performed later:

1. A BID decimal operand is unpacked into sign, decimal exponent `e`, coefficient `c`, and post-normalization correction `k`.
2. For binary80 targets, later conversion code rejects trivial overflow when `e >= 4933` and clamps trivial underflow with `if (e <= -4985) e = -4985`.
3. The adjusted exponent indexes this chunk's table family by adding the `4985` bias to the base pointer.
4. `breakpoints_binary80[index]` supplies a threshold `m_min` used to choose between two reciprocal multiplier tables.
5. `exponents_binary80[index] - k` supplies the provisional binary80 exponent, with a later `+1` correction when the coefficient is above the breakpoint.

The visible chunk supplies the data for steps 4 and 5 over part of the valid decimal-exponent domain.

## State And Invariants

- Both tables have file-local `static const` storage. They are immutable after compilation and carry no runtime state.
- The table entries are position-sensitive. Consumers do not store explicit decimal exponent keys; they rely on the fixed bias `+4985` and contiguous array order.
- `breakpoints_binary80[]` entries are 128-bit thresholds represented as two `UINT64` words. Later code compares them with normalized `UINT128` coefficients via `le128`.
- `exponents_binary80[]` entries are signed integer approximations used to seed the binary80 exponent path. The values are monotonically increasing in the visible range, usually by 3 or 4.
- The binary80 table set must stay aligned across `breakpoints_binary80[]`, `exponents_binary80[]`, `multipliers1_binary80[]`, and `multipliers2_binary80[]`; later code uses the same biased index for all of them.
- Because the chunk starts in the middle of `breakpoints_binary80[]` and ends in the middle of `exponents_binary80[]`, this report cannot validate full table cardinality locally.

## Dependencies

- Type definitions and arithmetic helpers come from earlier includes and neighboring chunks, especially `bid_internal.h`, `UINT128`, `UINT256`, `UINT384`, `le128`, `__mul_128x256_to_384`, `srl256`, and binary80 packing helpers.
- Compilation of this region depends on `__ENABLE_BINARY80__`; if binary80 support is disabled, these tables and their consumers are omitted.
- The table data depends on the decimal-to-binary conversion algorithm used throughout `bid_binarydecimal.c`: normalized BID coefficients, decimal exponent ranges, reciprocal multiplication, breakpoint comparison, and round/sticky-word rounding.
- Later binary80 conversion functions also depend on `multipliers1_binary80[]` and `multipliers2_binary80[]`, which are outside this chunk.
- Exception and rounding behavior is handled by later executable code using `rnd_mode`, `roundbound_128`, `pfpsf`, `OVERFLOW_EXCEPTION`, `UNDERFLOW_EXCEPTION`, and `INEXACT_EXCEPTION`; this chunk only provides lookup constants.

## Risks And Edge Cases

- The line range begins mid-initializer. A reviewer must inspect the earlier chunk to identify the declaration, opening brace, preprocessor guard, and first table entries.
- The line range ends mid-`exponents_binary80[]`. The closing entries, closing brace, and transition to `multipliers1_binary80[]` are outside this report.
- A single incorrect integer literal in either table can cause wrong rounding, wrong exponent selection, or incorrect breakpoint branch decisions in `bid*_to_binary80`.
- The biased-index contract is fragile: changing the clamp bounds, the `+4985` offset, or table order independently would create out-of-bounds access or silent numeric misconversion.
- The data is dense and generated-looking, so ordinary code review is unlikely to catch transcription errors. Validation should compare against the generator or high-precision reference conversions.
- Binary80 behavior is platform- and configuration-sensitive. The table is compiled only under `__ENABLE_BINARY80__`, while the binary80 representation and return helpers are defined elsewhere.
- Since `breakpoints_binary80[]` is complete within this chunk but its start is not visible, this chunk alone cannot prove the first entry corresponds to decimal exponent `-4985`.

## Unresolved Cross-Chunk References

- The declaration and first half of `breakpoints_binary80[]` are before line 11304.
- The tail of `exponents_binary80[]`, plus `multipliers1_binary80[]` and `multipliers2_binary80[]`, are after line 23593.
- The binary80 conversion functions that consume these tables are much later in the file, around the `bid32_to_binary80`, `bid64_to_binary80`, and `bid128_to_binary80` implementations.
- The definitions of `UINT128`, table word ordering, comparison helpers, shift helpers, reciprocal multiplication helpers, rounding tables, exception flags, and binary80 packing macros are outside this chunk.
- The source or script that generated these constants is not visible in this chunk.
- This is only a chunk report. It does not merge adjacent reports and does not mark any checklist item complete.
