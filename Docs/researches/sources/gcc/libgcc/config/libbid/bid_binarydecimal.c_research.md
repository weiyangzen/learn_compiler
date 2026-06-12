# Research: sources/gcc/libgcc/config/libbid/bid_binarydecimal.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2c5dcea7ef3c_0001: lines 1-5886
- chunk_d64c7df8ece6_0002: lines 5887-11303
- chunk_b701a4aacb59_0003: lines 11304-23593
- chunk_cdafc941c461_0004: lines 23594-29967
- chunk_09c92b20fcea_0005: lines 29968-35048
- chunk_a86cd2b7e46c_0006: lines 35049-40133
- chunk_793a26d8d9ed_0007: lines 40134-45216
- chunk_e2ef0e30becd_0008: lines 45217-50297
- chunk_6977d8417148_0009: lines 50298-55385
- chunk_a29a6ead32f8_0010: lines 55386-60464
- chunk_de6c14a3d130_0011: lines 60465-65586
- chunk_4eceb9b6eb4d_0012: lines 65587-70892
- chunk_0c92b2762d10_0013: lines 70893-83428
- chunk_3f9171f9e75a_0014: lines 83429-89483
- chunk_88f69131c3db_0015: lines 89484-94564
- chunk_24ec03558920_0016: lines 94565-99649
- chunk_cff508c823b4_0017: lines 99650-104732
- chunk_ee836838d9b5_0018: lines 104733-109813
- chunk_1dd0a98c79bf_0019: lines 109814-114901
- chunk_118d4f345441_0020: lines 114902-119980
- chunk_c138a768016b_0021: lines 119981-125724
- chunk_8ef733a7b860_0022: lines 125725-133418
- chunk_d29e6400bf01_0023: lines 133419-138526
- chunk_aa9a50cd2f4a_0024: lines 138527-143919
- chunk_283532a6bd1e_0025: lines 143920-147382

## Synthesized Findings

### chunk_2c5dcea7ef3c_0001 lines 1-5886

# Chunk Research: chunk_2c5dcea7ef3c_0001

Source: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 1-5886

## Scope

This chunk covers the top of GCC libbid's binary/decimal conversion implementation. It contains the file license, the direct include of `bid_internal.h`, low-level integer helper macros, endian-aware binary80 layout support, packing and unpacking macros for IEEE binary formats and BID decimal formats, overflow/special-value return helpers, shared rounding tables, and the complete binary32/binary64 conversion tables. The chunk ends inside the `static const UINT128 breakpoints_binary80[]` initializer under `#if __ENABLE_BINARY80__`.

No public conversion function body is defined in this line range. The callable conversion APIs declared in `bid_functions.h`, such as `bid32_to_binary32`, `bid64_to_binary64`, `bid128_to_binary80`, and the inverse binary-to-BID functions, are implemented much later in this source file. This chunk is mostly infrastructure and immutable lookup data consumed by those later functions.

## APIs And Data Surface

The visible local API surface is macro-heavy:

- Bit counting helpers: `clz32_nz`, `clz32`, `ctz32`, `clz64_nz`, `clz64`, `ctz64`, `clz128`, and `ctz128`.
- Multiword shifts and comparisons: `sll128_short`, `sll128`, `srl128_short`, `srl128`, `srl256`, `lt128`, and `le128`.
- Multiplication helpers: `__mul_128x256_to_384`, `__mul_10x64`, and `__mul_10x256_to_256`.
- Binary result packers: `return_binary32`, `return_binary64`, `return_binary80`, `return_binary128`, plus zero, infinity, NaN, max-finite, and overflow wrappers.
- BID decimal result packers: `return_bid32`, `return_bid64`, `return_bid128`, plus zero, infinity, NaN, max-finite, and overflow wrappers.
- Binary input unpackers: `unpack_binary32`, `unpack_binary64`, `unpack_binary80`, and `unpack_binary128`.
- BID input unpackers: `unpack_bid32`, `unpack_bid64`, and `unpack_bid128`.

These macros are not standalone exported APIs, but they are the local implementation interface for the rest of the file. Many deliberately contain `return` statements or write `*pres` depending on `DECIMAL_CALL_BY_REFERENCE`, so they are only safe inside the conversion function shapes expected by libbid.

The chunk also defines one local type:

- `BID_BINARY80LDOUBLE`, a union between `BINARY80` and a field struct for the 80-bit extended format, with field order controlled by `BID_BIG_ENDIAN`.

The visible immutable tables are:

- `roundbound_128[]`, 20 `UINT128` entries indexed by `4 * rounding_mode + 2 * sign + low_bit`.
- `power_five[]`, 49 `UINT128` powers of five, from `5^0` through `5^48`.
- `breakpoints_binary32[]`, `exponents_binary32[]`, `multipliers1_binary32[]`, and `multipliers2_binary32[]`, the complete binary32 decimal-to-binary lookup set.
- `breakpoints_binary64[]`, `exponents_binary64[]`, `multipliers1_binary64[]`, and `multipliers2_binary64[]`, the complete binary64 decimal-to-binary lookup set.
- The opening 569 entries of `breakpoints_binary80[]`; the initializer continues after the chunk boundary.

All named tables have internal linkage through `static const`.

## Control Flow

There are no ordinary function bodies in this chunk, but several macros encode control flow that later functions splice into their bodies.

Packing macros build result bit patterns from raw sign, exponent, and coefficient fields. In value-return mode they return the value directly; in `DECIMAL_CALL_BY_REFERENCE` mode they assign through `pres` and return `void`. The overflow wrappers inspect `rnd_mode`: toward-zero and directed rounding away from overflow return the largest finite value, while other modes return infinity.

Binary unpackers decode input sign/exponent/significand fields, then branch on zero, subnormal, infinity, and NaN cases. Subnormal binary inputs are normalized with leading-zero counts, adjust the true exponent, set `DENORMAL_EXCEPTION`, and force trailing-zero count `t = 0`. NaN unpacking preserves payload bits into the common high/low payload form and sets `INVALID_EXCEPTION` for signaling NaNs before dispatching to the caller-provided `nan` macro.

BID unpackers decode the compact BID combination-field encoding. They distinguish normal and special encodings, reject noncanonical coefficients by treating them as zero, normalize finite coefficients into a binary range, and report signaling NaNs through `INVALID_EXCEPTION`. `unpack_bid128` also compares against the maximum valid decimal128 coefficient and canonicalizes out-of-range finite encodings to zero.

The table flow is external to this chunk but visible by later references in the same file. Decimal-to-binary conversions clamp decimal exponent ranges, look up a breakpoint and approximate output exponent, compare the normalized coefficient against that breakpoint, choose `multipliers1_*` or `multipliers2_*`, multiply by the reciprocal multiplier, then use `roundbound_128[]` to decide whether to increment the provisional binary significand.

## State And Invariants

The chunk contributes no mutable file-scope state. Its effective state is immutable macro definitions and positional lookup data.

Important invariants:

- The rounding-mode numeric values must match the table encoding. The chunk enforces this with a preprocessor `#error` if `ROUNDING_TO_NEAREST`, `ROUNDING_DOWN`, `ROUNDING_UP`, `ROUNDING_TO_ZERO`, or `ROUNDING_TIES_AWAY` differ from the expected `0..4` values.
- The `*_nz` leading-zero helpers must not receive zero. The safe wrappers handle zero for `clz32`, `clz64`, and `clz128`, while unpacking paths call `_nz` only after checking nonzero coefficients.
- The 128-bit and 256-bit helper macros assume libbid's limb order, where `w[0]` is the low limb for internal arithmetic. External binary128 packing/unpacking uses `LOW_128W` and `HIGH_128W` for host endian layout.
- Shift macros document restricted cases: the `_short` variants require `0 < c < 64`, and `srl256` assumes a shift count below 64. Later callers must honor those preconditions.
- BID packers assume exponent and coefficient are already within the target format's canonical range. They select small-coefficient vs large-coefficient BID encoding by threshold, but do not independently validate decimal precision.
- The binary32 table family is consumed with base offset `+ 80`, and each complete binary32 table has matching positional semantics.
- The binary64 table family is consumed with base offset `+ 358`, and each complete binary64 table has matching positional semantics.
- Binary80 table consumers use base offset `+ 4985`; only the beginning of `breakpoints_binary80[]` is visible here, so full alignment cannot be validated from this chunk alone.

## Dependencies

Direct dependencies come from `bid_internal.h` and the headers it includes:

- Integer and aggregate types: `UINT32`, `UINT64`, `UINT128`, `UINT256`, `UINT384`, and `UINT512`.
- Floating types and configuration: `BINARY80`, `BINARY128`, `BID_BIG_ENDIAN`, `LOW_128W`, `HIGH_128W`, `DECIMAL_CALL_BY_REFERENCE`, and `__ENABLE_BINARY80__`.
- Rounding and exception constants: `ROUNDING_TO_NEAREST`, `ROUNDING_DOWN`, `ROUNDING_UP`, `ROUNDING_TO_ZERO`, `ROUNDING_TIES_AWAY`, `DENORMAL_EXCEPTION`, `INVALID_EXCEPTION`, `OVERFLOW_EXCEPTION`, `INEXACT_EXCEPTION`, and `UNDERFLOW_EXCEPTION`.
- Multiword arithmetic macros used by local helpers, such as `__mul_64x256_to_320`, `__add_carry_out`, and `__add_carry_in_out`.
- Conversion function calling-convention macros and exception-state parameters used by the later function bodies that include these local macros.

Compiler dependencies include GCC/Clang builtins for `__builtin_clz`, `__builtin_clzl`, `__builtin_clzll`, `__builtin_ctz`, `__builtin_ctzl`, and `__builtin_ctzll`, plus support for the selected 80-bit and 128-bit binary floating types.

## Risks

- The macros are statement-like and often evaluate parameters multiple times. Passing expressions with side effects would be unsafe; existing call sites appear to pass lvalues or simple values.
- Several macros contain embedded `return` statements, so they are tightly coupled to the surrounding function signatures and `DECIMAL_CALL_BY_REFERENCE` mode.
- Shift helpers rely on avoiding undefined shift counts such as 64 in the `_short` paths. A caller-side range mistake could silently create wrong multiword arithmetic.
- Special-value handling is format-sensitive. Incorrect payload shifts, quiet/signaling-NaN bit interpretation, or endian field layout would corrupt NaN propagation or exception flags.
- The lookup tables are visually repetitive generated numeric data. Manual edits can compile cleanly while breaking rounding for narrow exponent/coefficient ranges.
- Positional table alignment is critical. Adding, deleting, or reordering a single entry in any breakpoint, exponent, or multiplier table can desynchronize exponent mapping and reciprocal selection.
- The chunk boundary splits `breakpoints_binary80[]`. Local syntax and entry count for that array cannot be validated without later chunks.
- The overflow wrappers depend on the precise directed-rounding comparison `(rnd_mode == ((s != 0) ? ROUNDING_UP : ROUNDING_DOWN))`; changing rounding enum values without updating this logic would alter overflow results.

## Unresolved Cross-Chunk References

- `breakpoints_binary80[]` starts at line 5317 and continues after line 5886. The next chunk begins with the following entries, so this chunk alone cannot verify the array closing brace or final entry count.
- `exponents_binary80[]`, `multipliers1_binary80[]`, and `multipliers2_binary80[]` are much later in the file and must align positionally with `breakpoints_binary80[]`.
- The conversion functions that consume the binary32, binary64, and binary80 table families appear near the end of the file, outside this chunk. Their exact overflow, underflow, rounding, and result-packing paths are only indirectly visible here.
- Later binary-to-decimal conversion functions also consume `power_five[]` and `roundbound_128[]`; their control flow and valid index ranges are outside this line range.
- Binary128 lookup tables and binary128 conversion-specific logic are not visible in this chunk.


### chunk_d64c7df8ece6_0002 lines 5887-11303

# Chunk Research: chunk_d64c7df8ece6_0002

Source: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 5887-11303

## Scope

This chunk is a contiguous middle slice of the `static const UINT128 breakpoints_binary80[]` initializer, guarded by the surrounding `#if __ENABLE_BINARY80__` block that begins before this line range. It contains no function definitions, macro definitions, branches, loops, or direct exports. Every line is a two-limb `UINT128` constant written as `{{low64ull, high64ull}}`.

## APIs And Data Surface

- The chunk contributes entries to `breakpoints_binary80[]`, a file-local lookup table used only inside this translation unit.
- Each initializer depends on the libbid `UINT128` layout, whose storage is `UINT64 w[2]`; the code later reads these entries as `m_min.w[1]` and `m_min.w[0]`.
- The array is not externally visible because it is declared `static const`. Its effective API is positional: later conversion routines index it with `(breakpoints_binary80 + 4985)[e]`.
- The chunk does not declare callable APIs. The public or semi-public conversion routines that consume this table appear much later: `bid32_to_binary80`, `bid64_to_binary80`, and `bid128_to_binary80`.

## Control Flow

There is no executable control flow inside the requested lines. Runtime control flow involving these constants occurs in the later decimal-to-binary80 conversion path:

- The input BID decimal is unpacked into sign, exponent, coefficient, and coefficient post-correction state.
- The decimal exponent `e` is clamped at the low end to `-4985`, while high-end overflow is handled before table lookup.
- `m_min = (breakpoints_binary80 + 4985)[e]` selects one breakpoint for the current decimal exponent.
- The normalized coefficient is compared with that breakpoint using `le128`.
- The comparison chooses either `multipliers1_binary80[]` or `multipliers2_binary80[]`; choosing the second multiplier also increments the provisional binary exponent.

This chunk therefore influences a branch that is outside the chunk: for decimal exponents whose table index lands in lines 5887-11303, the constants decide which reciprocal multiplier and exponent adjustment are used.

## State And Invariants

- State is immutable compile-time data. There is no writable state or side effect in this chunk.
- The constants must remain in exact order. The later code assumes a direct exponent-to-index mapping using a base offset of `4985`.
- The `breakpoints_binary80[]`, `exponents_binary80[]`, `multipliers1_binary80[]`, and `multipliers2_binary80[]` tables must have matching positional semantics. Any insertion, deletion, or transposition in this chunk would desynchronize the decision threshold from the exponent and multiplier tables.
- The chunk starts and ends inside the same array initializer, so syntactic validity depends on the previous chunk providing the declaration/opening entries and a later chunk providing the remaining entries plus the closing `};`.

## Dependencies

- `bid_internal.h` and included libbid headers define integer types, exception flags, BID formats, and conversion support macros.
- `UINT128` layout is required for the nested initializer shape and for later `.w[0]`/`.w[1]` access.
- Later users depend on local helpers/macros such as `le128`, `__mul_128x256_to_384`, `srl256`, `roundbound_128`, and binary80 packing macros, although this chunk itself does not invoke them.
- The entire table is conditional on binary80 support through `__ENABLE_BINARY80__`; if binary80 is disabled, this data and its consumers are excluded.

## Risks

- The main risk is table corruption rather than local logic. A single wrong literal can cause incorrect rounding or wrong exponent selection for a narrow range of decimal-to-binary80 conversions.
- Because lookup is positional, off-by-one errors are plausible if code generation or manual edits alter entry count before or inside this chunk.
- The table is very large and visually repetitive, which makes review by inspection weak. Regeneration from the mathematical source or exhaustive conversion tests are safer than manual edits.
- Endianness-sensitive assumptions are indirect: the initializer targets the `UINT128.w[]` representation used by libbid arithmetic, not an external byte encoding.

## Unresolved Cross-Chunk References

- The array declaration and early entries begin before line 5887, so this chunk alone cannot verify the exact first exponent represented by `breakpoints_binary80[]`.
- The array closing brace and final entry count are after line 11303, so this chunk alone cannot prove the table length matches the later `+ 4985` indexing range.
- `exponents_binary80[]`, `multipliers1_binary80[]`, and `multipliers2_binary80[]` are outside this range; their alignment with these breakpoints must be validated in other chunks.
- The consuming functions are outside this range, so exception behavior, rounding modes, and binary80 packing are visible only through surrounding context, not through local code in this chunk.


### chunk_b701a4aacb59_0003 lines 11304-23593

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


### chunk_cdafc941c461_0004 lines 23594-29967

# Chunk Research: chunk_cdafc941c461_0004

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 23594-29967

## Scope And Role

This chunk is a generated constant-table segment used by BID decimal-to-binary80 conversion code. It contains no executable function bodies. The visible range starts in the middle of `static const int exponents_binary80[]`, closes that array at line 25158, then begins `static const UINT256 multipliers1_binary80[]` at line 25160 and continues through part of that array. The `multipliers1_binary80` array itself continues beyond this chunk.

The tables belong to the binary80 conversion data set that also includes `breakpoints_binary80[]` before this chunk and `multipliers2_binary80[]` after it. Later conversion APIs index these tables as `(table + 4985)[e]`, so the table entries are logically aligned by decimal exponent `e` over the supported binary80 conversion exponent range.

Within this line range:

- Lines 23594-25158 are the tail 1,564 integer entries of `exponents_binary80[]`, with values increasing from `27689` through `32882`.
- Lines 25160-29967 define the first 2,404 `UINT256` entries of `multipliers1_binary80[]`, each represented as four `uint64` limbs in a nested initializer.
- The chunk boundary at line 23594 cuts into an already-open array initializer.
- The chunk boundary at line 29967 cuts into an already-open `multipliers1_binary80[]` initializer; the next entry continues on line 29968.

## APIs And Entry Points

No callable APIs are defined in this chunk. The data is consumed by binary80 conversion entry points later in the same file:

- `bid32_to_binary80`
- `bid64_to_binary80`
- `bid128_to_binary80`

Those functions unpack BID decimal inputs, normalize coefficients, clamp or check decimal exponents, then look up:

- `breakpoints_binary80[e + 4985]` to choose the scaling branch.
- `exponents_binary80[e + 4985]` to compute the provisional binary80 exponent.
- `multipliers1_binary80[e + 4985]` when the normalized coefficient is at or below the breakpoint.
- `multipliers2_binary80[e + 4985]` when the normalized coefficient is above the breakpoint, with a one-binade exponent increment.

The actual binary80 result construction, rounding, exception flagging, and NaN/Inf/zero handling are outside this chunk.

## Control Flow

There is no local control flow. Runtime control flow involving these constants occurs in later conversion routines:

1. Decimal input is unpacked by `unpack_bid32`, `unpack_bid64`, or `unpack_bid128`.
2. The decimal coefficient is normalized to a binary range suitable for reciprocal multiplication.
3. Decimal exponent `e` is rejected for trivial overflow at `e >= 4933` and clamped for trivial underflow at `e <= -4985`.
4. `exponents_binary80[e + 4985]` provides the approximate output exponent before coefficient-size correction.
5. A breakpoint comparison selects either `multipliers1_binary80[e + 4985]` or `multipliers2_binary80[e + 4985]`.
6. A `128 x 256 -> 384` multiplication plus fixed shift produces a provisional binary80 significand.
7. Later code handles subnormal shifting, rounding via round/sticky words, overflow/underflow/inexact flags, and final binary80 packing.

This chunk supplies steps 4 and part of step 5 for the `multipliers1` branch.

## State And Data

`exponents_binary80[]` is `static const int` state. Its values are generated monotonic approximations used as a base-2 exponent estimate for powers of ten over the binary80 conversion domain. This chunk is only the tail of the array; the declaration and earlier entries start at line 15239.

`multipliers1_binary80[]` is `static const UINT256` state. Each initializer has four 64-bit limbs, for example:

- low/middle/high limb fields are stored in the `UINT256` representation used by the libbid multi-precision helpers.
- entries are selected by the same shifted decimal exponent index as `exponents_binary80[]`.
- the first visible entry at line 25160 corresponds to the first entry of the full `multipliers1_binary80[]` array, not to the first line of this chunk.

The state is immutable at runtime. Correctness depends on positional alignment rather than named fields: the `n`th exponent entry, `n`th breakpoint entry, `n`th `multipliers1` entry, and `n`th `multipliers2` entry must all describe the same decimal exponent.

## Dependencies

Visible type dependencies:

- `UINT256`, defined elsewhere in the libbid support types, provides four 64-bit words through `.w[]`.
- Integer literal suffix `ull` assumes the target C compiler supports unsigned long long constants wide enough for each 64-bit limb.

Runtime dependencies outside this chunk:

- `breakpoints_binary80[]`, declared before this chunk, must have the same index domain.
- `multipliers2_binary80[]`, declared after this chunk, must have the same index domain.
- Binary80 conversion helpers later in this file depend on `le128`, `lt128`, `__mul_128x256_to_384`, `srl256`, `roundbound_128`, `return_binary80`, `return_binary80_ovf`, and BID unpacking helpers.
- The conversion routines assume the table base offset `+ 4985` matches the minimum clamped decimal exponent.

## Risks And Edge Cases

The main risk is table misalignment. Since callers use pointer arithmetic with `+ 4985`, any missing, extra, or reordered entry in `exponents_binary80[]`, `breakpoints_binary80[]`, `multipliers1_binary80[]`, or `multipliers2_binary80[]` would silently associate a decimal exponent with the wrong binary exponent or reciprocal multiplier.

The chunk boundaries are unsafe editing points. Line 23594 starts inside `exponents_binary80[]`, and line 29967 ends inside `multipliers1_binary80[]`; reviewing or regenerating only this chunk cannot validate complete initializer syntax or full array length.

Generated constant integrity is critical. A single changed limb in `multipliers1_binary80[]` can produce incorrect rounding for a narrow exponent/coefficient region, likely surfacing only in high-precision directed tests around breakpoint boundaries, subnormal transitions, or halfway cases.

The `exponents_binary80[]` values are large positive entries near the binary80 maximum exponent range. Off-by-one errors in this tail would affect overflow-edge and largest-finite conversions, especially because later code checks overflow after rounding and exponent adjustment.

The code does not carry explicit array-size assertions near the declarations. If a future regeneration changes one table length but not the others, normal C compilation may still succeed while conversion indexing becomes semantically wrong.

## Unresolved Cross-Chunk References

The beginning of `exponents_binary80[]` and its declaration are outside this chunk, starting at line 15239. Earlier entries are required to confirm the full exponent domain, monotonic pattern, and total length.

`breakpoints_binary80[]` is defined before this chunk and is needed to explain exactly which coefficients select `multipliers1_binary80[]` versus `multipliers2_binary80[]`.

`multipliers1_binary80[]` continues after line 29967. The full table length, closing initializer, and final entries are outside this chunk.

`multipliers2_binary80[]` begins later at line 44946. It is the paired table for the alternate breakpoint branch and must be checked with this chunk's `multipliers1_binary80[]` entries.

The consuming binary80 conversion routines are much later in the file, around lines 144620-145020. Their full exception, rounding, subnormal, and packaging behavior is outside the requested range.


### chunk_09c92b20fcea_0005 lines 29968-35048

# Chunk Research: chunk_09c92b20fcea_0005

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 29968-35048

## Scope

This chunk is a middle slice of the `static const UINT256 multipliers1_binary80[]` table, which begins at line 25160 and continues beyond this chunk. The requested range starts inside one table initializer entry and ends inside another table initializer entry, so it does not contain the declaration, the closing brace, or any executable statements.

The visible content is a dense sequence of `UINT256` constants written as four 64-bit limbs (`ull` literals). These constants are reciprocal multipliers used by the decimal-to-binary80 conversion path when a normalized BID significand is on the lower side of the per-exponent breakpoint.

## APIs And Data Defined

- The chunk contributes part of `multipliers1_binary80[]`; it does not define a standalone API or function.
- Each entry has the shape `{{w0, w1, w2, w3}}`, matching `UINT256` from `bid_functions.h`, where `UINT256` stores `UINT64 w[4]`.
- The table is guarded by the broader `#if __ENABLE_BINARY80__` region that starts before the table family and ends after the BID-to-binary80 conversion routines.
- Counting visible initializers, this chunk contains about 2,540 `UINT256` entries. There are about 2,404 entries before the chunk in the same array and about 4,975 after it, for roughly 9,919 total `multipliers1_binary80[]` entries.
- Because callers index with `(multipliers1_binary80 + 4985)[e]`, this chunk corresponds approximately to decimal exponent indexes `e = 7389..9928` within the offset-indexed table, assuming each `{{...}}` initializer is one table element and no preprocessor condition splits this array.

## Control Flow

There is no direct control flow in this range. Runtime control flow enters this data only through later conversion routines:

- `bid32_to_binary80`, `bid64_to_binary80`, and `bid128_to_binary80` unpack BID input into sign `s`, decimal exponent `e`, decimal digit count/normalization shift `k`, and coefficient `c`.
- Those routines clamp very small decimal exponents to `-4985` and treat `e >= 4933` as a trivial overflow before table lookup.
- They load `m_min = (breakpoints_binary80 + 4985)[e]` and `e_out = (exponents_binary80 + 4985)[e] - k`.
- If `c <= m_min`, they choose `r = (multipliers1_binary80 + 4985)[e]`; otherwise they choose `multipliers2_binary80` and increment `e_out`.
- The selected `UINT256 r` is multiplied by the normalized 128-bit coefficient with `__mul_128x256_to_384`, shifted, rounded with sticky-word checks, adjusted for subnormal/overflow cases, and packaged as binary80.

This chunk therefore participates in the lower-branch multiplier lookup path only. The branch condition, multiplication, rounding, flag setting, and result packing are outside the requested range.

## State And Data Effects

- The table is `static const`, so it has internal linkage and read-only semantics.
- The chunk itself mutates no state and raises no floating-point status flags.
- Its values affect later computed state indirectly: the chosen `UINT256` multiplier influences the provisional binary80 significand `c_prov`, exponent correction behavior, final rounding, and whether `INEXACT_EXCEPTION`, `UNDERFLOW_EXCEPTION`, or `OVERFLOW_EXCEPTION` are raised by consuming routines.
- Correctness depends on positional alignment with the sibling `breakpoints_binary80[]`, `exponents_binary80[]`, and `multipliers2_binary80[]` tables. The code uses identical offset indexing by decimal exponent; no runtime bounds or consistency checks are visible around the lookups.

## Dependencies

- `UINT256` and `UINT64` are declared in `bid_functions.h`.
- The array is used only when `__ENABLE_BINARY80__` is enabled; `BINARY80` is the platform binary80 type selected in `bid_functions.h`.
- Consumers depend on helper macros/functions outside this chunk: `unpack_bid32`, `unpack_bid64`, `unpack_bid128`, `le128`, `lt128`, `__mul_128x256_to_384`, `srl256`, `sll128_short`, `roundbound_128`, `return_binary80`, and `return_binary80_ovf`.
- The table is part of a generated or precomputed constant family near `breakpoints_binary80[]`, `exponents_binary80[]`, `multipliers1_binary80[]`, and `multipliers2_binary80[]`.

## Risks And Invariants

- The chunk boundaries split table entries. Line 29968 is the final line of an initializer that began at line 29967, and line 35048 is the final visible line of an initializer that continues from line 35047. Any automated chunk processing must avoid treating this range as syntactically independent C.
- Positional integrity is the main invariant. Adding, removing, reordering, or corrupting one literal would shift or alter multiplier selection for a decimal exponent and could cause wrong rounding in BID-to-binary80 conversions.
- The decimal exponent lookup uses `(table + 4985)[e]`; callers must keep `e` within the range covered by all related binary80 tables. The visible consumer code clamps only the low side and exits early for high overflow.
- Limb order must remain consistent with `UINT256.w[0..3]` and the multiplication macro. Reversing or rewriting constants without preserving limb order would silently break numeric results.
- The constants are large unsigned literals. Porting or formatting tools must preserve the `ull` suffixes and avoid signed-overflow interpretation.
- Since this data is likely generated, manual editing is high risk unless the generator and validation procedure are known.

## Unresolved Cross-Chunk References

- The declaration of `multipliers1_binary80[]` is before this chunk, and the closing part of the table is after it.
- The exact mathematical formula or generator for these constants is not visible in this range.
- The corresponding entries in `breakpoints_binary80[]`, `exponents_binary80[]`, and `multipliers2_binary80[]` are outside this chunk and must be checked to verify full exponent-to-table alignment.
- The consuming conversion functions are far later in the file, outside this chunk.
- Any tests that validate binary80 conversion accuracy and rounding behavior are outside this source range.


### chunk_a86cd2b7e46c_0006 lines 35049-40133

# Chunk Research: chunk_a86cd2b7e46c_0006

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 35049-40133

## Scope

This chunk is a middle slice of the file-scope static table `multipliers1_binary80[]`, declared earlier at line 25160 as `static const UINT256 multipliers1_binary80[]`. The requested range contains only initializer rows of that table and ends before the initializer closes. Each visible row is a `UINT256` value represented as four `ull` limbs inside nested braces.

Within this chunk, there are no function definitions, exported symbols, preprocessor branches, loops, or local variables. The operational behavior is indirect: these constants are consumed later by the BID decimal-to-80-bit-binary conversion APIs.

## APIs And Data Surface

Visible API/data surface:

- `multipliers1_binary80[]`: file-local, read-only `UINT256` lookup table. The chunk contributes entries to this table but does not show the declaration or closing brace.
- The table is indexed later with `(multipliers1_binary80 + 4985)[e]`, so the table index equals decimal exponent `e + 4985`.
- The requested line range contains 2570 complete `UINT256` entries, corresponding to table entries 4944 through 7513 when counted from the start of `multipliers1_binary80[]`.
- Under the converter's `+4985` bias, those visible entries correspond approximately to decimal exponent inputs `e = -41` through `e = 2528`.

Known consumers outside this chunk:

- `bid32_to_binary80`
- `bid64_to_binary80`
- `bid128_to_binary80`

Those consumers select `multipliers1_binary80[]` when a normalized decimal coefficient is less than or equal to the matching `breakpoints_binary80[]` entry; otherwise they use `multipliers2_binary80[]` and increment the provisional binary exponent.

## Control Flow

There is no executable control flow inside lines 35049-40133. The only "flow" represented by the chunk is data ordering:

1. A prior chunk starts `multipliers1_binary80[]` and provides lower-index/lower-exponent entries.
2. This chunk continues the ordered sequence of 256-bit reciprocal multiplier constants.
3. A following chunk continues the same initializer through its closing brace.
4. Later conversion functions use decimal exponent `e` to select a row, compare the coefficient against `breakpoints_binary80[]`, multiply the normalized coefficient by the selected 256-bit reciprocal, shift the 384-bit product, then round/package a `BINARY80` result.

For the `multipliers1_binary80[]` path specifically, the later control flow is:

1. Clamp very small decimal exponents to `-4985`; overflow early for `e >= 4933`.
2. Read `m_min = (breakpoints_binary80 + 4985)[e]`.
3. Compute `e_out = (exponents_binary80 + 4985)[e] - k`.
4. If `c <= m_min`, read `r = (multipliers1_binary80 + 4985)[e]`; otherwise use `multipliers2_binary80[]` and increment `e_out`.
5. Multiply `c` by `r` with `__mul_128x256_to_384`, shift right with `srl256`, round using `roundbound_128`, set exception flags, and return the binary80 payload.

## State

The chunk contributes immutable program state only:

- The constants are compile-time initialized and should reside in read-only data.
- There is no mutable state, no cached runtime state, and no side effects.
- Correctness depends on row order, row count, limb order, and exact 64-bit unsigned literal values.

The limb representation follows the surrounding libbid convention for multiword integer structs such as `UINT256`, where rows are written as four unsigned 64-bit words. Consumers treat each selected row as a whole 256-bit reciprocal multiplier.

## Dependencies

Dependencies visible from context and consumers:

- Type definitions: `UINT256`, `UINT128`, `UINT384`, `UINT64`, and `BINARY80`.
- Neighbor lookup tables: `breakpoints_binary80[]`, `exponents_binary80[]`, and `multipliers2_binary80[]`.
- Multiword arithmetic/comparison helpers: `le128`, `lt128`, `__mul_128x256_to_384`, and `srl256`.
- Rounding table: `roundbound_128`.
- BID unpacking and binary80 packing macros/functions: `unpack_bid32`, `unpack_bid64`, `unpack_bid128`, `return_binary80`, and binary80 exception helpers.
- Feature guard outside this chunk: the binary80 conversion APIs are under `#if __ENABLE_BINARY80__`, but this table declaration appears as file-scope data and is not visibly guarded within the requested lines.

## Risks

- Off-by-one table alignment is the main risk. The consumers use `+4985` pointer bias, so inserting, deleting, or reordering any initializer row changes conversion results for a range of decimal exponents.
- Literal transcription errors are high impact and hard to review manually. A single wrong `ull` limb can corrupt rounding for only a narrow exponent interval, making failures sparse and test-case dependent.
- This chunk begins and ends in the middle of a static initializer. It cannot be validated as a standalone syntactic unit; merge/research logic must preserve continuity with adjacent chunks.
- The table is large and mechanical. Formatting-only edits can still be dangerous if they accidentally change commas, braces, suffixes, or row boundaries.
- Consumer correctness assumes the chosen `multipliers1_binary80[]` row is paired with the same-index rows from `breakpoints_binary80[]` and `exponents_binary80[]`. Any regenerated table must update those tables consistently.

## Unresolved Cross-Chunk References

- Declaration and opening of `multipliers1_binary80[]` are before this chunk, at line 25160.
- Entries before line 35049 are required to establish the complete row index mapping and to validate that this chunk starts at table entry 4944.
- Entries after line 40133 continue the same table; the requested chunk ends before the table closes.
- The paired `multipliers2_binary80[]` table begins later at line 44946 and is selected by the same conversion functions when the breakpoint comparison chooses the higher provisional exponent path.
- The actual binary80 conversion APIs are much later in the file around lines 144620-145025, so the final merged file report should connect this table chunk with those executable conversion paths.


### chunk_793a26d8d9ed_0007 lines 40134-45216

# Chunk Research: chunk_793a26d8d9ed_0007

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 40134-45216

## Scope

This chunk is a static-data slice in the `#if __ENABLE_BINARY80__` section of `bid_binarydecimal.c`. It contains no function bodies and no preprocessor control-flow of its own. The range starts in the middle of `static const UINT256 multipliers1_binary80[]`, carries that array through its closing brace, then starts `static const UINT256 multipliers2_binary80[]` and includes its first 135 entries.

The visible source in this chunk is generated-style decimal/binary conversion lookup data:

- `multipliers1_binary80[]` tail, from line 40134 through the array close at line 44944.
- `multipliers2_binary80[]` declaration and prefix, from line 44946 through the chunk end at line 45216.

Both arrays are `UINT256` tables. `UINT256` is a four-`UINT64` limb struct declared in `bid_functions.h`; the surrounding libbid code treats `w[0]` as the low-order limb and `w[3]` as the high-order limb. Each table initializer entry is written as four unsigned 64-bit constants.

## APIs And Entry Points

This chunk exposes no callable API. It contributes internal file-scope constants used by binary integer decimal conversion routines that are compiled only when `__ENABLE_BINARY80__` is true.

The relevant static arrays are:

- `multipliers1_binary80[]`: declared earlier at line 25160 and closed in this chunk at line 44944. The full array has 9,919 `UINT256` entries. This chunk contributes 2,405 entries, beginning after 7,514 earlier entries.
- `multipliers2_binary80[]`: declared at line 44946. The full array ends later at line 64730 and also has 9,919 `UINT256` entries. This chunk contributes the first 135 entries.

The consumers visible later in the same source file are:

- `bid32_to_binary80`
- `bid64_to_binary80`
- `bid128_to_binary80`

Each conversion routine indexes the related binary80 table family with `(table + 4985)[e]`, after clamping underflow-side decimal exponents to `e = -4985` and treating `e >= 4933` as a trivial overflow case. The 9,919-entry size matches the inclusive exponent index range `[-4985, 4933]`.

## Control Flow

There is no executable control flow inside lines 40134-45216. Runtime control flow enters these constants only through later BID-decimal-to-binary80 conversion routines.

The consumer pattern is consistent across `bid32_to_binary80`, `bid64_to_binary80`, and `bid128_to_binary80`:

1. The decimal BID operand is unpacked into sign `s`, decimal exponent `e`, binary scale correction `k`, and coefficient `c`.
2. The coefficient is normalized toward the binary80 conversion precision model. For `bid32` and `bid64`, the code shifts the coefficient and adjusts `k`; `bid128` already has a wide coefficient path.
3. The code rejects trivial overflow at `e >= 4933` and clamps trivial underflow-side exponents with `if (e <= -4985) e = -4985`.
4. It reads `m_min = (breakpoints_binary80 + 4985)[e]` and `e_out = (exponents_binary80 + 4985)[e] - k`.
5. It compares the normalized coefficient against the breakpoint. If `c <= m_min`, it selects `r = (multipliers1_binary80 + 4985)[e]`; otherwise it selects `r = (multipliers2_binary80 + 4985)[e]` and increments `e_out`.
6. The selected `UINT256` reciprocal multiplier is multiplied by the 128-bit coefficient through `__mul_128x256_to_384`, then the product is shifted and rounded into a binary80 significand.

This chunk therefore supplies precomputed reciprocal multipliers for two adjacent exponent-binade choices. `multipliers1_binary80` is used on the lower side of the breakpoint; `multipliers2_binary80` is used when the coefficient crosses the breakpoint and the provisional binary exponent is bumped.

## State

The chunk declares and initializes immutable static state only. There are no local variables, heap allocations, mutable globals, status flags, or side effects in this line range.

Important state properties:

- The arrays have internal linkage through `static const`, so their symbol names are private to this translation unit.
- The tables reside in read-only data in normal builds.
- Correctness depends on positional alignment among `breakpoints_binary80[]`, `exponents_binary80[]`, `multipliers1_binary80[]`, and `multipliers2_binary80[]`; all are indexed with the same `+4985` decimal-exponent bias.
- The chunk starts and ends inside aggregate initializer lists. Its data cannot be reordered, regenerated partially, or counted independently without preserving the surrounding entries.

## Dependencies

Direct type and macro dependencies include:

- `UINT256` from `bid_functions.h`, included transitively through `bid_internal.h`.
- `UINT64` constants with `ull` suffixes for the four limbs of each `UINT256`.
- `__ENABLE_BINARY80__`, which gates the complete binary80 table and conversion region.

Runtime consumers depend on other table families and arithmetic helpers outside this chunk:

- `breakpoints_binary80[]`, declared earlier in the binary80 table region.
- `exponents_binary80[]`, declared earlier at line 15239.
- The full `multipliers1_binary80[]`, whose beginning is before this chunk.
- The full `multipliers2_binary80[]`, whose remainder continues after this chunk through line 64730.
- `le128`, `lt128`, `srl256`, and `__mul_128x256_to_384` macros from the top of this file.
- `roundbound_128[]` for rounding decisions after reciprocal multiplication.
- BID unpacking and binary80 return macros such as `unpack_bid32`, `unpack_bid64`, `unpack_bid128`, `return_binary80`, and `return_binary80_ovf`.

## Risks And Edge Cases

- The line range starts in the middle of `multipliers1_binary80[]` and ends in the middle of `multipliers2_binary80[]`. A chunk-local review cannot verify all table entries or array lengths without cross-checking adjacent chunks.
- The tables are positional, not self-describing. Any inserted, removed, duplicated, or reordered initializer changes the meaning of every later exponent index while still compiling cleanly.
- `multipliers1_binary80[]` and `multipliers2_binary80[]` must remain exactly aligned with `breakpoints_binary80[]` and `exponents_binary80[]`. The later code uses the same biased index for all four arrays and performs no runtime length or consistency check.
- The boundary at line 44944/44946 is important: `multipliers1_binary80` closes immediately before `multipliers2_binary80` starts. Missing commas or braces around this transition would be a compile-time failure, while wrong numeric constants would be a silent numerical-correctness bug.
- The constants are 64-bit limbs of 256-bit reciprocal multipliers. A single digit error can affect rounding, overflow/underflow flagging, or tie handling for decimal-to-binary80 conversions at specific exponents.
- The consumer code relies on the exponent range `[-4985, 4933]`. If future changes adjust the overflow/underflow cutoffs, binary80 precision assumptions, or exponent bias, these arrays must be regenerated as a coherent set.
- The `UINT256` limb order is implicit in the arithmetic macros. Porting or regenerating the table with high-to-low limb order would compile but produce incorrect conversion results.

## Unresolved Cross-Chunk References

- The declaration and first 7,514 entries of `multipliers1_binary80[]` are before line 40134.
- The remaining 9,784 entries of `multipliers2_binary80[]` continue after line 45216 and close at line 64730.
- The binary80 table family also includes `breakpoints_binary80[]` and `exponents_binary80[]`, both outside this chunk, and all four arrays must be interpreted together.
- The `#if __ENABLE_BINARY80__` opening is earlier at line 5315, and its closing `#endif` is later at line 64732.
- The conversion routines that consume this data are much later in the file, around lines 144620-145023.
- The provenance or generator for these numeric constants is not visible in this chunk. This report can identify their use and indexing contract but cannot independently prove each reciprocal multiplier value.


### chunk_e2ef0e30becd_0008 lines 45217-50297

# Chunk Research: chunk_e2ef0e30becd_0008

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 45217-50297

## Scope

This chunk is a contiguous slice of the generated `static const UINT256 multipliers2_binary80[]` lookup table. The table starts at line 44946 under `#if __ENABLE_BINARY80__` and continues far beyond this chunk to line 64730. The requested range begins after the table's first 135 entries and ends in the first physical line of a later entry.

The visible data consists only of `UINT256` initializer rows, each encoded as four `unsigned long long` limbs inside `{{ ... }}`. There are no function bodies, branches, macros, type definitions, or declarations introduced in this line range.

## APIs And Data Contract

The chunk contributes entries to the file-local table:

- `multipliers2_binary80[]`: a `static const UINT256` array used as the second reciprocal-multiplier table for BID decimal to 80-bit binary floating-point conversion.

Each logical entry has this shape:

```c
{{w0ull, w1ull, w2ull, w3ull}},
```

where `UINT256` is represented by four 64-bit words. The table is indexed by decimal exponent after biasing by `4985` in the conversion code:

```c
r = (multipliers2_binary80 + 4985)[e];
```

Because 135 complete entries appear between the table declaration and this chunk, line 45217 starts at table index 135, corresponding to decimal exponent `e = -4850`. Counting initializer starts in this chunk gives 2541 visible entry starts through line 50297. The chunk therefore covers complete entries for indexes 135 through 2674, corresponding to `e = -4850` through `e = -2311`, and line 50297 starts index 2675, corresponding to `e = -2310`, whose remaining limbs are outside the requested range on line 50298.

The array as a whole aligns with the other binary80 conversion tables:

- `breakpoints_binary80[]` begins at line 5317 and has 9919 `UINT128` entries.
- `exponents_binary80[]` begins at line 15239 and provides the matching approximate binary exponents.
- `multipliers1_binary80[]` begins at line 25160 and has 9919 `UINT256` entries.
- `multipliers2_binary80[]` begins at line 44946 and has 9919 `UINT256` entries.

## Control Flow

There is no local control flow in this chunk. Runtime control flow reaches these constants from the binary80 conversion functions later in the same file:

- `bid32_to_binary80`
- `bid64_to_binary80`
- `bid128_to_binary80`

The relevant conversion flow is:

1. Unpack a BID decimal input into sign `s`, decimal exponent `e`, normalization correction `k`, and binary-normalized coefficient `c`.
2. Clamp very small exponents to `e = -4985` and reject trivially overflowing exponents at `e >= 4933`.
3. Read `m_min = (breakpoints_binary80 + 4985)[e]` and `e_out = (exponents_binary80 + 4985)[e] - k`.
4. Compare the normalized coefficient against `m_min` using `le128`.
5. If `c <= m_min`, use `multipliers1_binary80[e + 4985]`; otherwise use `multipliers2_binary80[e + 4985]` and increment `e_out`.
6. Multiply the 128-bit coefficient by the chosen 256-bit reciprocal multiplier using `__mul_128x256_to_384`.
7. Shift the product to obtain the provisional 80-bit significand, then round using sticky words and `roundbound_128`.

This chunk supplies constants for step 5 when the coefficient falls above the breakpoint for the covered exponent range.

## State And Semantics

The table is immutable compile-time state. Its semantic value depends on position, not on named keys. Any insertion, deletion, reordering, or off-by-one split would corrupt conversions because the code indexes by exponent arithmetic rather than by a checked structure.

The constants are reciprocal scaling factors used to convert decimal powers into a binary80 significand/exponent pair. For entries in this chunk, the covered exponent range is negative, so these constants participate in conversion of very small decimal magnitudes, including subnormal and near-underflow binary80 results after the later exponent-underflow adjustment.

The table is one half of a bipartite selection. `breakpoints_binary80[]` divides each decimal-exponent interval into two cases; `multipliers1_binary80[]` handles coefficients at or below the breakpoint, and this table handles coefficients above it while also causing the caller to bump `e_out`. Correctness depends on all three tables using identical index order and length.

## Dependencies

Visible and nearby dependencies include:

- `UINT256`, `UINT384`, `UINT128`, and related limb structures from `bid_internal.h`.
- `__ENABLE_BINARY80__`, which gates the whole binary80 table section and all binary80 conversion functions.
- `breakpoints_binary80[]`, `exponents_binary80[]`, and `multipliers1_binary80[]`, which must remain synchronized with `multipliers2_binary80[]`.
- `le128`, `lt128`, `srl256`, and `__mul_128x256_to_384`, defined near the top of this file and used by the consumers.
- `roundbound_128[]`, rounding-mode parameters, and exception flag plumbing used after table lookup.
- BID unpacking macros/functions such as `unpack_bid32`, `unpack_bid64`, and `unpack_bid128`.
- Binary80 packing helpers such as `return_binary80`, `return_binary80_ovf`, `return_binary80_zero`, `return_binary80_inf`, and `return_binary80_nan`.

The data also depends on the generation algorithm that produced these reciprocal constants. That generator is not visible in this chunk; the source file embeds the generated values directly.

## Risks And Edge Cases

- The chunk begins and ends inside a generated array. It should not be treated as a standalone syntactic unit: the declaration, opening brace, and earlier entries are before the range, while the table continuation and closing brace are after it.
- Line 50297 is only the first line of a `UINT256` entry. The rest of that logical initializer is on line 50298, outside the requested range. Any chunk-local parser that assumes the last line completes an entry will see an incomplete constant.
- The table index is implicit. A missing or extra initializer in any prior chunk would shift every later decimal exponent mapping and silently produce wrong conversions.
- The data is guarded by `__ENABLE_BINARY80__`. Builds without binary80 support do not compile or use these constants; builds with binary80 support rely on the table being present and exactly synchronized with the consumer code.
- Because this is generated numeric data, manual edits are high risk. There is no local invariant in the chunk that proves a four-limb value is the right reciprocal multiplier for its exponent.
- The covered exponent range includes negative exponents that can feed underflow/subnormal handling in `bid*_to_binary80`. Small changes may only surface under difficult rounding-mode and exception-flag tests.

## Unresolved Cross-Chunk References

- The table declaration and first 135 entries are before this chunk. They are needed to establish the exact array name, preprocessor guard, and initial index alignment.
- The logical entry started on line 50297 completes on line 50298 in the following chunk. That following chunk is needed for a syntactically complete view of the final visible initializer.
- The rest of `multipliers2_binary80[]`, including its closing brace and `#endif`, appears after this chunk and is required to verify total length and full alignment with the other binary80 tables.
- The generation source or script for these constants is not visible here, so the mathematical derivation of each limb value remains outside this chunk.
- The consuming conversion functions are much later in the file around lines 144621-145023. Their reports are needed for full runtime behavior, rounding behavior, and exception-flag semantics.


### chunk_6977d8417148_0009 lines 50298-55385

# Chunk Research: chunk_6977d8417148_0009

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 50298-55385

## Scope

This chunk is an interior slice of a large static initializer. The enclosing object is `static const UINT256 multipliers2_binary80[]`, which begins at line 44946 and closes at line 64730. The requested range contains only continuation rows of that array: repeated `UINT256` aggregate literals, each represented as four unsigned 64-bit limbs in nested braces.

The chunk does not contain function declarations, exported APIs, macro definitions, local labels, loops, conditionals, or table terminators. It is data-only code in the `__ENABLE_BINARY80__` area, with both the declaration start and declaration end outside this chunk.

## APIs And Data Contracts

- Provides a contiguous middle segment of `multipliers2_binary80[]`.
- Each row has the form `{{ limb0, limb1, limb2, limb3 }}` with all limbs written as `...ull` constants.
- The row type is `UINT256`, so callers expect four 64-bit words using the project-wide `UINT256` layout.
- The array has internal linkage through `static const`; it is not an external ABI symbol, but it is part of the implementation contract for decimal-to-binary80 conversion in this file.
- No individual entry has a named API. Correctness depends on positional indexing, not symbolic lookup.

## Control Flow

There is no executable control flow in lines 50298-55385. Control flow enters this data indirectly through table lookups elsewhere:

- `bid32_to_binary80` selects `multipliers2_binary80` when the normalized coefficient is greater than the `breakpoints_binary80` value for the current decimal exponent.
- `bid64_to_binary80` uses the same selection rule.
- `bid128_to_binary80` uses the same selection rule.

In those consumers, the lookup shape is `(multipliers2_binary80 + 4985)[e]`. The decimal exponent `e` is clamped on the low side to `-4985`, rejected for trivial overflow at `e >= 4933`, and then used as an offset into `breakpoints_binary80`, `exponents_binary80`, `multipliers1_binary80`, or `multipliers2_binary80`. When `multipliers2_binary80` is selected, callers increment `e_out` by one before multiplying the normalized coefficient by the selected reciprocal multiplier.

## State And Invariants

- The data is immutable at runtime because the array is `static const`.
- The table is order-sensitive. The Nth initializer in this chunk must remain aligned with the same exponent slot in adjacent arrays such as `breakpoints_binary80`, `exponents_binary80`, and `multipliers1_binary80`.
- There is no local mutable state, no exception flag handling, and no direct rounding state in the chunk. Rounding and exception state are handled by consuming conversion functions after the multiplier lookup.
- The four-limb constants are precomputed reciprocal/scaling multipliers for binary80 conversion. The chunk provides part of the high-precision multiplication input used by `__mul_128x256_to_384`.

## Dependencies

Visible direct dependencies:

- `UINT256` type definition and limb layout from libbid headers included elsewhere in this source.
- C unsigned long long literal width and initialization rules.
- The enclosing `__ENABLE_BINARY80__` conditional region, inferred from the matching `#endif` after the full `multipliers2_binary80[]` initializer.

Visible downstream dependencies:

- `bid32_to_binary80`, `bid64_to_binary80`, and `bid128_to_binary80` read `multipliers2_binary80`.
- These consumers also depend on `breakpoints_binary80`, `exponents_binary80`, `multipliers1_binary80`, comparison helper `le128`, multiplication helper `__mul_128x256_to_384`, and shift helper `srl256`.
- The consumers assume the `+ 4985` base offset maps exponent `e == -4985` to table index zero.

## Risks

- Any changed, inserted, deleted, or reordered initializer row would silently alter binary80 conversion results for one or more decimal exponent ranges.
- A single incorrect limb can produce wrong rounding, wrong overflow/underflow boundary behavior, or incorrect significand bits after the 128-by-256 multiplication.
- Because the chunk is in the middle of a large initializer, syntax errors are easy to introduce through missing braces, commas, or `ull` suffixes, and may be diagnosed far from the edited line.
- Positional coupling to sibling tables is not locally verifiable from this chunk alone. The chunk does not show the array start, row count, generation method, or relation to exponent indices.
- The data volume makes manual review weak; generator provenance or independent numeric tests are more reliable than inspecting constants by eye.

## Unresolved Cross-Chunk References

- The declaration start at line 44946 is outside this chunk; earlier chunks must document the exact array name, compile-time guard, and any comments explaining how the table was generated.
- The initializer continues past line 55385 and closes at line 64730; later chunks must confirm final row count, syntax closure, and any following binary80 table boundaries.
- The sibling tables `breakpoints_binary80`, `exponents_binary80`, and `multipliers1_binary80` are outside this chunk but must stay index-aligned with this table.
- The conversion consumers around lines 144620-144990 are outside this chunk and define the actual algorithmic meaning of `multipliers2_binary80`.
- The definition of `UINT256` and limb ordering is not visible in the chunk; any merged report should tie this table layout to the libbid integer type declarations.


### chunk_a29a6ead32f8_0010 lines 55386-60464

# Chunk Research: chunk_a29a6ead32f8_0010

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 55386-60464

## Scope

This chunk is a contiguous middle slice of the `static const UINT256 multipliers2_binary80[]` lookup table, which is compiled only inside `#if __ENABLE_BINARY80__`. The table starts at line 44946 and ends at line 64730, so this range contains no function bodies or macro definitions; it is purely constant data for BID decimal to 80-bit binary floating-point conversion.

The chunk begins exactly at a table entry start and ends on the first line of another table entry. Counting entry starts from the array initializer, lines 55386-60464 cover table indices 5246 through 7785, corresponding to decimal exponent slots `e = 261` through `e = 2800` under the consumer expression `(multipliers2_binary80 + 4985)[e]`. The final visible entry at line 60464 is incomplete in this chunk; its remaining initializer words continue after the requested range.

## APIs And Entry Points

No callable API is defined in this line range. The exposed artifact is part of the file-local constant:

- `multipliers2_binary80[]`: an array of `UINT256` values, each initialized as four 64-bit unsigned limbs with `ull` suffixes.

The table is consumed by the binary80 conversion entry points outside this chunk:

- `bid32_to_binary80`
- `bid64_to_binary80`
- `bid128_to_binary80`

All three consumers choose between `multipliers1_binary80` and `multipliers2_binary80` after comparing a normalized decimal coefficient against `breakpoints_binary80`.

## Control Flow

There is no local control flow in this chunk. Runtime control flow involving this data occurs in the three binary80 conversion routines:

1. The BID input is unpacked into sign `s`, decimal exponent `e`, coefficient `c`, and binary normalization adjustment `k`.
2. Very large decimal exponents trigger immediate overflow handling; very small exponents are clamped to `-4985`.
3. The routines load `m_min = (breakpoints_binary80 + 4985)[e]` and `e_out = (exponents_binary80 + 4985)[e] - k`.
4. If `c <= m_min`, they use `multipliers1_binary80`; otherwise they use `multipliers2_binary80` and increment `e_out`.
5. The chosen `UINT256` multiplier is multiplied by the normalized 128-bit coefficient with `__mul_128x256_to_384`.
6. The product is shifted, rounded with `roundbound_128`, checked for underflow/overflow, and packaged as a binary80 result.

This chunk therefore participates only in the second branch of the breakpoint decision, for exponent slots in the visible table-index range.

## State And Data Effects

The chunk contributes read-only static data. It has no direct writes, no exception flag updates, and no mutable global state.

Indirect state effects occur when a conversion routine uses one of these constants:

- The selected multiplier affects the provisional significand `c_prov` produced from the reciprocal multiplication.
- The same branch increments `e_out`, so the multiplier value and exponent table value must remain coordinated.
- The resulting round and sticky words drive `INEXACT_EXCEPTION` and `UNDERFLOW_EXCEPTION`.
- If rounding spills into the next binade, `e_out` can be incremented again; if `e_out >= 32767`, `OVERFLOW_EXCEPTION | INEXACT_EXCEPTION` is raised.

## Dependencies

This table slice depends on type and macro definitions earlier in the file or included BID headers:

- `UINT256`, represented through a `.w` limb array layout compatible with nested aggregate initializers.
- `UINT128` and `UINT384`, used with this table by the conversion routines.
- `__ENABLE_BINARY80__`, which gates all binary80 tables and conversion APIs.
- Arithmetic and comparison macros used by consumers: `le128`, `__mul_128x256_to_384`, `srl256`, and `lt128`.
- Neighboring binary80 tables: `breakpoints_binary80`, `exponents_binary80`, and `multipliers1_binary80`.
- Rounding and packaging support: `roundbound_128`, `return_binary80`, `return_binary80_ovf`, and the exception flag macros.

The table's indexing contract is external to this chunk: consumers offset each binary80 table by `4985`, so array index `i` must match decimal exponent `e = i - 4985` across all four binary80 tables.

## Risks And Invariants

- The chunk is dense generated numeric data. A single changed limb can cause silent wrong rounding for a specific decimal exponent/coefficient region.
- The four-limb order must match `UINT256`'s expected word order and the multiplication macro's interpretation of `r.w[0]` through `r.w[3]`.
- `multipliers2_binary80` must stay aligned with `breakpoints_binary80`, `exponents_binary80`, and `multipliers1_binary80`. Insertions or deletions in only one table would shift every subsequent exponent mapping.
- Values in this table are used only when the normalized coefficient is above the matching breakpoint. If a breakpoint or multiplier pair is inconsistent, the conversion may choose the wrong binade and compensate with an incorrect `e_out`.
- The line range ends inside an initializer entry. Any merged report must join this boundary with the following chunk before treating the last visible entry as complete.
- The data is under `#if __ENABLE_BINARY80__`; builds with binary80 disabled neither compile nor use this chunk.

## Unresolved Cross-Chunk References

- The start of `multipliers2_binary80[]`, including its declaration and earlier exponent slots, is before this chunk.
- The end of the current table entry beginning at line 60464, the remainder of the table, and the closing `#endif` are after this chunk.
- The numeric-generation method or proof for the reciprocal constants is not visible in this chunk.
- The conversion routines that consume these entries are much later in the file, around the binary80 BID conversion section.
- The definitions of `UINT256`, exception flags, rounding modes, and return/unpack macros are outside the requested range.


### chunk_de6c14a3d130_0011 lines 60465-65586

# Chunk Research: chunk_de6c14a3d130_0011

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 60465-65586

## Scope

This chunk is table data inside `bid_binarydecimal.c`. It starts in the middle of the `static const UINT256 multipliers2_binary80[]` initializer, reaches the end of the binary80-only table section, closes the `#if __ENABLE_BINARY80__` block, and then begins the `static const UINT128 breakpoints_binary128[]` initializer. There are no function bodies, public API declarations, or executable statements in this exact range.

## APIs And Data

Visible data objects:

- `multipliers2_binary80[]`: the chunk contains a continuation of this `static const UINT256` table. The declaration starts earlier at line 44946, so the chunk does not include the array name or type at its own start. Entries are four-`UINT64` limbs wrapped in the local `UINT256` aggregate layout.
- `breakpoints_binary128[]`: the chunk includes the declaration at line 64736 and the first part of this `static const UINT128` table. Entries are two-`UINT64` limbs wrapped in the local `UINT128` aggregate layout.

The chunk also contains the `#endif // matches #if __ENABLE_BINARY80__` at line 64732. That preprocessor boundary means the preceding `multipliers2_binary80[]` data is compiled only when binary80 support is enabled, while `breakpoints_binary128[]` is outside that conditional.

No callable API is implemented here. The tables are file-local implementation details because they are declared `static const`.

## Control Flow

There is no direct control flow in this chunk. Its effect is through indexed lookups performed later by conversion routines:

- `multipliers2_binary80[]` is used by the binary80 conversion path when the normalized decimal coefficient is above the corresponding binary80 breakpoint. The later functions select `multipliers1_binary80[]` or `multipliers2_binary80[]` and increment the provisional binary exponent when the second multiplier table is chosen.
- `breakpoints_binary128[]` is used by binary128 conversion functions to decide which reciprocal multiplier table to use for a decimal exponent and coefficient. Later code indexes it as `(breakpoints_binary128 + 5000)[e]` after clamping low decimal exponents to `-5000`.

The relevant consumers are outside this chunk:

- `bid32_to_binary80`, `bid64_to_binary80`, and `bid128_to_binary80` use `(multipliers2_binary80 + 4985)[e]`.
- `bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128` use `(breakpoints_binary128 + 5000)[e]`, then select `multipliers1_binary128[]` or `multipliers2_binary128[]`.

## State And Invariants

The state in this chunk is immutable compile-time state. Correctness depends on positional correspondence among several generated tables:

- `multipliers2_binary80[]` must align with `breakpoints_binary80[]`, `exponents_binary80[]`, and `multipliers1_binary80[]` for the same shifted exponent index base of `4985`.
- `breakpoints_binary128[]` must align with `exponents_binary128[]`, `multipliers1_binary128[]`, and `multipliers2_binary128[]` for the shifted exponent index base of `5000`.
- Each table entry represents a precomputed threshold or reciprocal multiplier used for correctly rounded decimal BID to binary floating-point conversion.

Because the array entries are addressed by pointer offset plus signed decimal exponent, an off-by-one entry, missing element, or changed ordering would silently corrupt conversion results rather than causing a local compile-time error.

## Dependencies

Local types and macros used by the table declarations are defined outside this chunk:

- `UINT128` and `UINT256` aggregate layouts.
- `__ENABLE_BINARY80__`, which controls whether the binary80 table tail is compiled.

Runtime conversion code outside this chunk also depends on helper macros and tables not defined in this range:

- `le128`, `__mul_128x256_to_384`, `srl256`, `roundbound_128`, and packing/unpacking helpers such as `unpack_bid32`, `unpack_bid64`, `unpack_bid128`, `return_binary80`, and `return_binary128`.
- Companion tables `breakpoints_binary80[]`, `exponents_binary80[]`, `multipliers1_binary80[]`, `exponents_binary128[]`, `multipliers1_binary128[]`, and `multipliers2_binary128[]`.

## Risks

- The chunk starts at line 60465 inside an existing `UINT256` entry. Research or edits limited strictly to the chunk cannot independently validate the first visible binary80 table entry against its array declaration.
- The chunk ends at line 65586 in the middle of `breakpoints_binary128[]`. The complete table length and closing initializer are outside the chunk.
- The constants are dense generated numeric data. Manual edits are high risk because a single wrong limb can affect rounding, overflow, underflow, or inexact behavior for a narrow range of decimal exponents.
- Conditional compilation around `__ENABLE_BINARY80__` makes binary80 table coverage build-dependent. A build without binary80 support will not compile the first section of this chunk, while binary128 breakpoints remain active.
- The index-base assumptions, `4985` for binary80 and `5000` for binary128, are encoded in later conversion routines rather than near the visible data entries.

## Unresolved Cross-Chunk References

- The declaration and beginning of `multipliers2_binary80[]` are before this chunk, starting at line 44946.
- The earlier binary80 companion tables and their consumers are outside this chunk: `breakpoints_binary80[]`, `exponents_binary80[]`, `multipliers1_binary80[]`, and conversion functions around lines 144620-145025.
- The rest of `breakpoints_binary128[]` continues after this chunk until its closing initializer near line 74671.
- Binary128 companion tables and consumers are outside this chunk: `exponents_binary128[]` begins near line 74673, `multipliers1_binary128[]` near line 84609, `multipliers2_binary128[]` near line 104425, and the binary128 conversion functions begin near line 145029.


### chunk_4eceb9b6eb4d_0012 lines 65587-70892

# Chunk Research: chunk_4eceb9b6eb4d_0012

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 65587-70892

## Scope

This chunk is a contiguous middle slice of the `static const UINT128 breakpoints_binary128[]` initializer. It contains 5,306 data rows, each with two `UINT64` words in the local `UINT128` layout:

```c
{{low_word_ull, high_word_ull}},
```

The table begins before this chunk at line 64736 and continues after this chunk until line 74671. No function definitions, macros, conditional compilation directives, or executable statements occur inside the requested line range.

## APIs And Exports

No public API is declared or defined in this chunk. The enclosing symbol is file-local:

- `breakpoints_binary128[]`: `static const UINT128`, used as a decimal-exponent-indexed breakpoint table for conversions from BID decimal formats to IEEE binary128.

Because the symbol is `static const`, this chunk contributes read-only translation-unit state only. The table is not exported through headers and has no direct linkage outside `bid_binarydecimal.c`.

## Data Semantics

The rows in this chunk are precomputed 128-bit threshold values. Later conversion code indexes the enclosing table as `(breakpoints_binary128 + 5000)[e]`, so logical decimal exponent `e` maps to table index `e + 5000`. The visible consumers clamp very small `e` values to `-5000`, reject trivial overflow at `e >= 4933`, then use the breakpoint to choose between two reciprocal multiplier tables.

Each row stores a `UINT128` as `w[0]` then `w[1]`. The definition of `UINT128` in the libbid headers is an aligned struct containing `UINT64 w[2]`, so the initializer order matters for comparisons such as:

```c
le128(c.w[1], c.w[0], m_min.w[1], m_min.w[0])
```

The chunk therefore represents exact threshold data, not arbitrary constants. Any row-level change can alter a rounding boundary for binary128 conversion.

## Control Flow

There is no local control flow in this chunk. The relevant downstream control flow is visible later in the file in the three binary128 conversion paths:

- `bid32_to_binary128`
- `bid64_to_binary128`
- `bid128_to_binary128`

Those routines:

1. Unpack a BID decimal input into sign, decimal exponent `e`, coefficient `c`, and binary scaling correction `k`.
2. Normalize or shift `c` for reciprocal multiplication.
3. Return overflow early when `e >= 4933`.
4. Clamp `e <= -5000` to `-5000`.
5. Load `m_min = (breakpoints_binary128 + 5000)[e]`.
6. Load `e_out = (exponents_binary128 + 5000)[e] - k`.
7. Compare the coefficient against `m_min`.
8. Select `multipliers1_binary128` when `c <= m_min`, otherwise select `multipliers2_binary128` and increment `e_out`.
9. Multiply, round with `roundbound_128`, set exception flags, and package the binary128 result.

The data in this chunk participates specifically in step 5 and indirectly controls step 8.

## State

The only state introduced by this chunk is immutable table storage in the object file. It has no runtime mutation, allocation, locking, I/O, or hidden side effects.

Important state coupling:

- The table must remain index-aligned with `exponents_binary128[]`.
- It must remain index-aligned with `multipliers1_binary128[]` and `multipliers2_binary128[]`.
- Its logical index base is `5000`; negative decimal exponents rely on pointer offset indexing.
- Consumers assume the table covers at least exponent range `[-5000, 4932]`.

## Dependencies

Direct structural dependencies:

- `UINT128` layout from libbid headers.
- `UINT64` width and `ull` literal semantics.
- 16-byte alignment of `UINT128`, relevant for ABI/storage expectations.

Downstream computational dependencies:

- `le128` for breakpoint comparison.
- `exponents_binary128[]` for approximate binary exponent selection.
- `multipliers1_binary128[]` and `multipliers2_binary128[]` for reciprocal multiplication paths.
- `roundbound_128[]`, `lt128`, `__mul_128x256_to_384`, `srl256`, and binary128 return helpers in the later conversion routines.

## Risks

- **Generated-constant integrity:** The rows appear generated. A single transcription, regeneration, endian-order, or formatting error can cause wrong rounding only for narrow exponent/coefficient regions, making failures difficult to find with broad tests.
- **Index alignment:** This chunk is not self-delimiting. Inserting, deleting, or reordering any row shifts all following exponent mappings and desynchronizes the breakpoint table from the exponent and multiplier tables.
- **Boundary sensitivity:** Consumers use `<=` against `m_min`; off-by-one errors in a breakpoint can select the wrong reciprocal multiplier and adjust `e_out` incorrectly.
- **Portability assumptions:** The initializer assumes `UINT128` is exactly two 64-bit words ordered as `w[0]`, `w[1]`. A future layout change would invalidate all table consumers.
- **Review difficulty:** The chunk contains thousands of numeric constants with no local comments or checksums. It is hard to audit manually without the generator or independent recomputation tests.

## Unresolved Cross-Chunk References

- The start of `breakpoints_binary128[]` is outside this chunk at line 64736; earlier chunks are needed to document the table declaration and first logical entries.
- The end of `breakpoints_binary128[]` is outside this chunk at line 74671; later chunks are needed to confirm total row count and closing syntax.
- The sibling arrays `exponents_binary128[]`, `multipliers1_binary128[]`, and `multipliers2_binary128[]` are outside this chunk and must be researched with their own ranges to verify alignment and generation policy.
- The consuming conversion functions are outside this chunk around lines 145093, 145233, and 145368; their full behavior, exception handling, and rounding guarantees require later-function research.
- No generator script or provenance comment is visible in this chunk, so the source of these constants remains unresolved from this slice alone.


### chunk_0c92b2762d10_0013 lines 70893-83428

# Chunk Research: chunk_0c92b2762d10_0013

Source: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 70893-83428

## Scope

This chunk is entirely static lookup-table data used by decimal-to-binary128 conversion code elsewhere in `bid_binarydecimal.c`. It does not define callable functions, macros, exported symbols, or runtime branches inside the requested lines. The chunk begins in the middle of `breakpoints_binary128`, closes that array, then starts `exponents_binary128` and continues partway through that array.

## APIs And Data Surfaces

- `breakpoints_binary128`: declared before this chunk at line 64736 as `static const UINT128 breakpoints_binary128[]`. Lines 70893-74671 contain the tail of the initializer and the closing `};`.
- `exponents_binary128`: declared at line 74673 as `static const int exponents_binary128[]`. Lines 74673-83428 contain its declaration and first 8,756 integer entries, ending mid-initializer because the array continues past this chunk.
- The data is file-local because both arrays are `static const`. There is no ABI-level export from this chunk.
- `UINT128` comes from libbid internal integer types included through `bid_internal.h`; each breakpoint entry is initialized as two 64-bit limbs using the project convention `{{lo, hi}}`/`w[0]`, `w[1]`.

## Control Flow

There is no executable control flow in this chunk. The control-flow role is indirect:

- Conversion routines later in the file index these arrays with `(array + 5000)[e]`, after clamping or checking decimal exponent `e`.
- The visible later references are in the bid32, bid64, and bid128 to binary128 conversion paths: `m_min = (breakpoints_binary128 + 5000)[e]` and `e_out = (exponents_binary128 + 5000)[e] - k`.
- `breakpoints_binary128` feeds a branch that compares the normalized decimal coefficient with `m_min`; that choice selects one of the binary128 reciprocal multiplier tables and may increment the provisional binary exponent.
- `exponents_binary128` provides the base binary exponent estimate corresponding to the decimal exponent bucket before coefficient normalization correction `k`.

## State And Invariants

- The arrays are immutable static state compiled into the object file.
- The table indexing contract is centered at offset 5000. Entry index `i` corresponds to decimal exponent `e = i - 5000`.
- Within this chunk, `breakpoints_binary128` contributes entries with indexes 6156-9933, corresponding to exponent buckets `e = 1156..4933`. This is the end of the array.
- Within this chunk, `exponents_binary128` contributes entries with indexes 0-8755, corresponding to exponent buckets `e = -5000..3755`. The array continues beyond line 83428.
- `breakpoints_binary128` and `exponents_binary128` must have matching length and matching exponent mapping because later binary128 conversion code indexes both arrays with the same shifted exponent.
- The surrounding table family also includes `multipliers1_binary128` and `multipliers2_binary128`, which must stay aligned with these two arrays for the same exponent domain.

## Dependencies

- Type and limb-layout dependency: `UINT128` and its `w[]` layout from libbid internal headers.
- Arithmetic dependency: later code uses `le128`, `__mul_128x256_to_384`, and binary128 packing helpers with values derived from these tables.
- Rounding dependency: these table values are part of the reciprocal-multiplication path that computes provisional binary128 significands and exponent fields, then applies round/sticky-word rounding.
- Build dependency: because the initializers use `ull` constants, the compiler must support 64-bit unsigned long long constants; this is already assumed throughout libbid.

## Risks

- Off-by-one or missing-entry errors are high impact. The later `(table + 5000)[e]` pattern assumes complete coverage for the clamped/checked exponent interval and matching indexes across all binary128 tables.
- Any manual edit to a single literal can silently change correct rounding for a narrow exponent/coefficient interval.
- The chunk boundary splits both logical data structures: it starts inside `breakpoints_binary128` and ends inside `exponents_binary128`. Reviewing this chunk alone cannot prove table cardinality or alignment for the whole file.
- The table values are opaque generated constants. There is no local checksum, generator reference, or assertion visible in this chunk to validate them.
- Large static data increases object size and makes source review difficult; regression tests need numerical edge cases around breakpoint thresholds rather than line-level inspection alone.

## Unresolved Cross-Chunk References

- The declaration and first 6,156 entries of `breakpoints_binary128` are in earlier chunks.
- The remaining entries and closing brace of `exponents_binary128` are in a later chunk; this chunk ends before the initializer terminates.
- `multipliers1_binary128` starts after `exponents_binary128`, outside this chunk, and `multipliers2_binary128` is also outside this chunk.
- The conversion functions that consume these arrays are much later in the file, around the bid32/bid64/bid128 to binary128 paths.
- The provenance or generation method for the numeric constants is not visible in this chunk.


### chunk_3f9171f9e75a_0014 lines 83429-89483

# Chunk Research: chunk_3f9171f9e75a_0014

Source: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 83429-89483

## Scope

This chunk is table data used by BID decimal to binary128 conversion paths. It starts in the middle of the `static const int exponents_binary128[]` initializer, closes that array, and then begins the `static const UINT256 multipliers1_binary128[]` initializer. There is no executable function body in this chunk.

## APIs And Data

- `exponents_binary128[]`: visible here only as the tail of a long integer table. The chunk covers entries with values from `28972` at line 83429 through `32882` at line 84606, then the array closes at line 84607. The declaration begins earlier at line 74673.
- `multipliers1_binary128[]`: declared at line 84609 as `static const UINT256 multipliers1_binary128[]`. The chunk contains the first visible segment of this table from line 84610 through line 89483, but the table continues past the chunk end.
- `UINT256`: table element type with four 64-bit limbs in nested initializer syntax, e.g. `{{ limb0, limb1, limb2, limb3 }}`. The type definition is outside this chunk, via libbid internal headers.

The arrays are `static const`, so their public API surface is file-local symbol availability rather than external linkage. Their practical API is positional indexing by decimal exponent offset.

## Control Flow

There is no direct control flow inside this chunk. The visible data participates in later conversion control flow:

- Binary128 conversion functions clamp decimal exponent `e` at the lower bound `-5000` and treat exponents `>= 4933` as trivial overflow before indexing these tables.
- Callers use `(exponents_binary128 + 5000)[e]` to compute an approximate binary exponent.
- Callers choose between `(multipliers1_binary128 + 5000)[e]` and `(multipliers2_binary128 + 5000)[e]` based on comparison against `breakpoints_binary128`.
- The selected `UINT256` reciprocal multiplier is passed into `__mul_128x256_to_384` to produce a scaled provisional binary128 coefficient.

Observed call sites for `multipliers1_binary128` in this file are in `bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128` around lines 145099, 145239, and 145374.

## State

- The chunk defines immutable compile-time state only.
- State is positional: each table row must remain aligned with the corresponding decimal exponent index `e + 5000`.
- `exponents_binary128` appears to be a monotonic lookup table of binary exponent approximations for decimal exponent scaling.
- `multipliers1_binary128` stores one branch of reciprocal multipliers for binary128 conversion; the sibling table `multipliers2_binary128` starts later at line 104425 and handles the alternate breakpoint branch.

## Dependencies

- Depends on `UINT256` and integer typedefs/macros from `bid_internal.h` and adjacent libbid definitions.
- Depends on the earlier `breakpoints_binary128[]` table, declared at line 64736, for selecting `multipliers1_binary128` versus `multipliers2_binary128`.
- Depends on the sibling `multipliers2_binary128[]` table declared later at line 104425.
- Depends on consumers preserving the exponent range assumptions: `e <= -5000` is clamped to `-5000`, and `e >= 4933` returns overflow before indexing.
- Depends on generated-table consistency across `breakpoints_binary128`, `exponents_binary128`, `multipliers1_binary128`, and `multipliers2_binary128`.

## Risks

- Off-by-one table alignment is the main risk. Since callers index with `+ 5000`, the row for decimal exponent `e` must be at array index `e + 5000` across all related binary128 tables.
- The chunk boundary splits arrays: `exponents_binary128` begins before this chunk, and `multipliers1_binary128` continues after this chunk. Reviewing this chunk alone cannot prove total array length or full alignment.
- A single incorrect 64-bit limb in `multipliers1_binary128` can cause incorrectly rounded binary128 results for a narrow exponent/coefficient region, likely only visible in precision-sensitive tests.
- The initializer is very large and hand review is brittle. Mechanical regeneration or checksumming against the table generator would be safer than manual edits.
- The large `static const` tables increase object size; however, this is an intentional design tradeoff to avoid runtime high-precision scaling.

## Unresolved Cross-Chunk References

- Start of `exponents_binary128[]` and its declaration are outside this chunk at line 74673; earlier rows and comments/generation context must be reviewed elsewhere.
- End of `multipliers1_binary128[]` is outside this chunk, continuing beyond line 89483; total row count and closing syntax are unresolved here.
- `multipliers2_binary128[]` begins later at line 104425 and must be checked with this table for synchronized exponent indexing.
- The binary128 conversion routines using these tables are outside this chunk around lines 145027-145400.
- Type definitions for `UINT128`, `UINT256`, `UINT384`, arithmetic helpers, rounding helpers, and unpack/return macros are outside this chunk.


### chunk_88f69131c3db_0015 lines 89484-94564

# Chunk Research: chunk_88f69131c3db_0015

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 89484-94564

## Scope

This chunk is entirely inside the `static const UINT256 multipliers1_binary128[]` initializer. The table is declared before this chunk at line 84609 and continues past this chunk. The visible lines are a contiguous run of 256-bit constants, each encoded as four `UINT64` limbs in the `UINT256` layout from `bid_functions.h`.

The surrounding conversion code uses this table as one member of the binary128 conversion table set:

- `breakpoints_binary128[]`
- `exponents_binary128[]`
- `multipliers1_binary128[]`
- `multipliers2_binary128[]`

The chunk itself defines no functions, macros, exports, or runtime branches. Its main semantic content is table data used by later BID decimal-to-binary128 conversion routines.

## APIs And Data Defined

- The visible data contributes entries to `multipliers1_binary128[]`.
- Each entry has shape `{{lo0, lo1, hi0, hi1}}` as four unsigned 64-bit literal limbs, matching `UINT256 { UINT64 w[4]; }`.
- Values are compile-time constants with `ull` suffixes, so they are intended to be exact 64-bit unsigned initializers and not host floating-point computations.
- The source-visible API is file-local only because the array is `static const`; consumers are in this same translation unit.

The table is not a public libgcc ABI surface. It indirectly affects public conversion entry points such as `bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128`, which are defined much later in the file.

## Control Flow

There is no direct control flow in lines 89484-94564. Control flow enters this data only through lookup in later conversion routines.

The consumer pattern visible later in the file is:

1. A BID input is unpacked into sign, decimal exponent `e`, binary normalization adjustment `k`, and a coefficient `c`.
2. Very large positive exponents trigger an immediate overflow return, and very small exponents are clamped to `-5000`.
3. The code computes `m_min = (breakpoints_binary128 + 5000)[e]` and `e_out = (exponents_binary128 + 5000)[e] - k`.
4. It compares the normalized coefficient against the breakpoint with `le128`.
5. If the coefficient is less than or equal to the breakpoint, it loads `r = (multipliers1_binary128 + 5000)[e]`; otherwise it loads `multipliers2_binary128` and increments `e_out`.
6. The selected 256-bit reciprocal multiplier is multiplied by a 128-bit coefficient via `__mul_128x256_to_384`.
7. The product supplies provisional binary128 significand words plus round/sticky words used for final rounding, inexact, underflow, and overflow handling.

This chunk supplies only the `multipliers1_binary128` branch data for a subset of `e` indices. Which exact decimal exponent each row represents depends on the table declaration before this chunk and the row count accumulated from earlier chunks.

## State And Data Effects

- The array is immutable static storage. It has no runtime mutation, allocation, locking, or error path.
- Correctness state is positional: the Nth visible initializer must stay aligned with the same Nth entries in `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers2_binary128[]`.
- Because later consumers address the table with `(multipliers1_binary128 + 5000)[e]`, entries must cover the allowed exponent window after `e <= -5000` clamping and before `e >= 4933` overflow handling.
- The constants are part of the rounding state machine: a wrong limb can change the 384-bit product, which can change the provisional significand, round/sticky comparison, exception flags, and final binary128 result.

## Dependencies

- `UINT256` is defined in `bid_functions.h` as four `UINT64` words with 16-byte alignment.
- Consumers depend on helper macros and types in this same file and the libbid headers, including `UINT128`, `UINT384`, `le128`, `lt128`, `sll128_short`, `srl256`, and `__mul_128x256_to_384`.
- The conversion entry points also depend on BID unpacking macros/functions such as `unpack_bid32`, `unpack_bid64`, and `unpack_bid128`, plus rounding tables such as `roundbound_128`.
- The table must remain synchronized with generated or precomputed numeric data outside this chunk: `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers2_binary128[]`.

## Risks

- A single mistyped decimal literal is hard to review manually but can silently perturb correctly rounded decimal-to-binary128 conversion for one exponent interval.
- Inserting or deleting one initializer would shift all later indices and break alignment with the related binary128 tables.
- The chunk begins and ends mid-table, so local review cannot confirm the array length, the exact row index of the first visible entry, or whether the initializer closes correctly.
- The constants are endian-neutral at the C source level only if all code consistently interprets `UINT256.w[]` in the intended limb order. Consumers use word positions directly, so limb order is part of the contract.
- The table is large enough that compiler diagnostics may not identify semantic mistakes unless there is a syntax error or an out-of-range literal.

## Unresolved Cross-Chunk References

- The table declaration, first entry, and earlier rows are before line 89484.
- The rows after line 94564, the closing brace of `multipliers1_binary128[]`, and the declaration of `multipliers2_binary128[]` are in later chunks.
- The exact exponent-to-row mapping for this chunk requires counting entries from the beginning of `multipliers1_binary128[]` or consulting the full chunk manifest/merge output.
- The conversion routines that consume this table are later in the file around the `bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128` implementations.
- The provenance or generator for these constants is not visible in this chunk; validating the numeric values requires external generation logic or whole-file test vectors.


### chunk_24ec03558920_0016 lines 94565-99649

# Chunk Research: chunk_24ec03558920_0016

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 94565-99649

## Scope

This chunk is a middle slice of the generated/static lookup-table region in `bid_binarydecimal.c`. It contains only initializer data for the `static const UINT256 multipliers1_binary128[]` array, whose declaration is visible earlier at line 84609. The table continues beyond this chunk and is followed later by the sibling `multipliers2_binary128[]` table at line 104425.

The chunk starts inside a `UINT256` row that began at line 94564:

- line 94565 supplies the final two 64-bit limbs for the row begun immediately before the requested range.

The chunk ends inside a different `UINT256` row:

- line 99649 begins a row whose remaining limbs continue at line 99650 outside the requested range.

Within the requested range, the visible data is a sequence of `{{ ... }}` aggregate initializers, each representing a 256-bit multiplier as four `uint64` limbs in the local `UINT256` layout.

## APIs and Data Surface

No callable API, macro, typedef, or function body is defined in this chunk. The externally relevant symbol for this chunk is:

- `multipliers1_binary128[]`: `static const UINT256`, declared at line 84609 and populated through this chunk.

Observed consumers in the same source file use this table through indexed lookups:

- `bid32_to_binary128` uses `(multipliers1_binary128 + 5000)[e]` around line 145099.
- `bid64_to_binary128` uses `(multipliers1_binary128 + 5000)[e]` around line 145239.
- `bid128_to_binary128` uses `(multipliers1_binary128 + 5000)[e]` around line 145374.

Those callers pair this table with:

- `breakpoints_binary128[]`, declared at line 64736.
- `exponents_binary128[]`, declared at line 74673.
- `multipliers2_binary128[]`, declared at line 104425.

The chunk itself exposes no public linker symbol because the array is `static const`, but it is part of the implementation contract for decimal BID to IEEE binary128 conversion.

## Control Flow

There is no direct control flow in this line range. The control flow that consumes this data is in the decimal-to-binary128 conversion functions:

1. The converter unpacks a BID decimal input and obtains sign `s`, exponent `e`, coefficient `c`, and precision/normalization state `k`.
2. It checks exact small/integer cases before falling back to the table path.
3. It indexes `breakpoints_binary128` and `exponents_binary128` with `(table + 5000)[e]`.
4. It compares the coefficient against the breakpoint.
5. If the coefficient is within the first interval, it reads `multipliers1_binary128[e + 5000]`; otherwise it reads `multipliers2_binary128[e + 5000]` and adjusts the provisional exponent.
6. It multiplies the decimal coefficient by the selected 256-bit reciprocal multiplier with `__mul_128x256_to_384`.
7. It shifts, rounds with `roundbound_128`, sets inexact status when required, and packages the binary128 result.

This chunk contributes only to step 5 for the first multiplier branch. Any incorrect limb in this chunk changes the reciprocal multiplication used by the downstream rounding path for the corresponding exponent/coefficient interval.

## State and Invariants

The state represented by this chunk is immutable table state:

- Each row is a `UINT256` value encoded as four unsigned 64-bit limbs.
- The array order is semantically significant. Consumers do not search by value; they use direct exponent-indexed lookup with a base offset of `5000`.
- The row at each index must stay aligned with the same index in `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers2_binary128[]`.
- The table is generated/numeric data; there are no inline comments documenting individual rows in this chunk.

Approximate chunk position inside `multipliers1_binary128[]`:

- The table declaration is at line 84609.
- There are 4,977 row starts before line 94565 within this table, so line 94565 completes the row whose zero-based index is approximately 4,976.
- The requested range contains 2,570 visible row starts, but the last one at line 99649 is incomplete in this chunk.
- The full `multipliers1_binary128[]` table continues until just before line 104425, where `multipliers2_binary128[]` begins.

## Dependencies

Local compile-time dependencies:

- `UINT256` and related limb-bearing integer structs/unions must match the aggregate initializer shape used here.
- The compiler must accept large `unsigned long long` constants with the `ull` suffix.
- The file-level arithmetic helpers such as `__mul_128x256_to_384`, `srl256`, and comparison macros must interpret `UINT256.w[]` in the same limb order assumed by the table generator.

Runtime/conversion dependencies:

- `bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128` depend on this table for one branch of their exponent-scaled reciprocal multiplication.
- `breakpoints_binary128[]` selects whether `multipliers1_binary128[]` or `multipliers2_binary128[]` is used.
- `exponents_binary128[]` supplies the paired output exponent adjustment.
- `roundbound_128[]` and the rounding mode state determine whether the multiplication result is rounded up after this table contributes the scaled product.

## Risks

- Boundary corruption risk: both requested boundaries split table rows. A chunk-local review cannot validate the first visible row or last visible row without adjacent chunks.
- Alignment risk: adding, deleting, or reordering any row would silently desynchronize `multipliers1_binary128[]` from `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers2_binary128[]`.
- Numeric typo risk: a single wrong 64-bit limb can produce incorrectly rounded binary128 output only for a narrow exponent/coefficient region, making regressions hard to catch without targeted conversion tests.
- Generation provenance risk: the chunk contains no formula or checksum for the literals, so correctness depends on the generator or upstream source used to produce the table.
- Portability risk: the table assumes the local `UINT256` limb order and 64-bit unsigned literal width; changing these low-level representations would require regenerating or reinterpreting the table.

## Unresolved Cross-Chunk References

- The declaration and beginning of `multipliers1_binary128[]` are outside this chunk at line 84609 and earlier chunk ranges.
- The row that line 94565 completes starts at line 94564, outside this requested range.
- The row that starts at line 99649 completes at line 99650, outside this requested range.
- The closing brace and total row count of `multipliers1_binary128[]` are outside this chunk; they must be checked against the later table boundary before `multipliers2_binary128[]` at line 104425.
- The exact generation rule for the multiplier literals is not visible in this chunk.
- The downstream conversion functions that consume this table are outside this range, beginning much later around lines 145031-145452 for decimal-to-binary conversion entry points.


### chunk_cff508c823b4_0017 lines 99650-104732

# Chunk Research: chunk_cff508c823b4_0017

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: `99650-104732`

## Scope

This chunk is data, not executable code. It starts in the middle-to-late portion of the `static const UINT256 multipliers1_binary128[]` initializer and crosses the table boundary into the start of `static const UINT256 multipliers2_binary128[]`.

- Lines `99650-104423`: trailing entries of `multipliers1_binary128[]`.
- Line `104423`: closes `multipliers1_binary128[]`.
- Lines `104425-104732`: declaration and opening entries of `multipliers2_binary128[]`; the table continues after this chunk.

Both arrays are file-local constant lookup tables of 256-bit reciprocal multipliers used by decimal-to-binary128 conversion logic later in the file.

## APIs And Data Structures

No functions or callable APIs are defined in this line range. The visible API surface is internal static data:

- `multipliers1_binary128[]`: a `static const UINT256` table declared earlier at line `84609`; this chunk contains its tail only.
- `multipliers2_binary128[]`: a `static const UINT256` table declared at line `104425`; this chunk contains its beginning only.
- `UINT256`: a 256-bit aggregate represented as four 64-bit words. The table initializers use nested braces like `{{w0, w1, w2, w3}}`, matching the local libbid multiword integer layout.

Nearby comments before the table block describe these tables collectively: `exponents` gives output exponents, `breakpoints` chooses between candidate exponents, `multipliers1` and `multipliers2` provide corresponding reciprocal multipliers, and `coefflimits` supports exactness checks.

## Control Flow

There is no branch, loop, or runtime control flow in this chunk. Runtime behavior appears only through consumers outside the chunk:

- Decimal BID input is unpacked into sign, exponent, coefficient, and coefficient bit length.
- The coefficient is normalized or shifted for binary128 reciprocal multiplication.
- The caller computes a breakpoint lookup using `(breakpoints_binary128 + 5000)[e]` and an output exponent using `(exponents_binary128 + 5000)[e]`.
- If the coefficient is less than or equal to the breakpoint, the consumer selects `(multipliers1_binary128 + 5000)[e]`.
- Otherwise it selects `(multipliers2_binary128 + 5000)[e]` and increments the provisional binary exponent.
- The selected `UINT256` reciprocal multiplier is fed into `__mul_128x256_to_384`, followed by underflow compensation, round/sticky-word rounding, overflow checks, exception-flag updates, and binary128 packaging.

The chunk is therefore on a hot correctness path for BID32/BID64/BID128 to binary128 conversion, but the control flow lives later in the file around the `bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128` implementations.

## State And Invariants

The state in this chunk is immutable static storage:

- Table entries are compile-time constants with no runtime mutation.
- Each entry must remain in the exact order expected by exponent-indexed lookups.
- Consumers index the binary128 tables with an exponent offset of `+5000`, after clamping very small exponents to `-5000` and handling large exponents before lookup.
- The two multiplier tables must stay aligned with `breakpoints_binary128[]` and `exponents_binary128[]`: a given exponent index in all tables represents the same decimal exponent case.
- `multipliers1_binary128[]` and `multipliers2_binary128[]` represent the two reciprocal-multiplier choices split by the breakpoint test; swapping, deleting, or inserting one constant desynchronizes conversion results for many exponents.

Because the chunk begins inside one initializer and ends inside another, neither table's total length can be verified from this chunk alone.

## Dependencies

Visible and implied dependencies include:

- `UINT64`, `UINT128`, `UINT256`, and `UINT384` multiword integer types from libbid headers, especially `UINT256` for these constants and `UINT384` for the reciprocal product.
- `breakpoints_binary128[]` and `exponents_binary128[]`, which must be index-compatible with these multiplier tables.
- `le128`, `lt128`, `sll128_short`, `srl256`, and `__mul_128x256_to_384`, used by downstream conversion logic to select and apply these multipliers.
- Binary128 packaging and exceptional result helpers such as `return_binary128`, `return_binary128_ovf`, `return_binary128_zero`, `return_binary128_inf`, and `return_binary128_nan`.
- Exception flag constants such as `OVERFLOW_EXCEPTION`, `INEXACT_EXCEPTION`, and `UNDERFLOW_EXCEPTION`, which are set by the later conversion paths after using these tables.
- Rounding tables such as `roundbound_128[]`, which interact with the product produced from these constants.

## Risks

- A single incorrect 64-bit literal can cause silent one-ulp or larger conversion errors for a specific exponent range, especially near breakpoint and rounding boundaries.
- The table layout is manually generated-looking and very large; review by visual inspection is unreliable.
- The chunk boundary splits `multipliers1_binary128[]` and `multipliers2_binary128[]`, so local-only edits are likely to miss table-length and alignment invariants.
- Constants are stored as host C integer literals, so portability depends on `ull` being at least 64 bits and on the `UINT256` word-order contract used by libbid.
- Since downstream indexing uses `(table + 5000)[e]`, any length mismatch or offset mismatch among `breakpoints_binary128`, `exponents_binary128`, `multipliers1_binary128`, and `multipliers2_binary128` would compile but can index the wrong reciprocal.
- The data is `static const`, so compilers may place it in read-only data; size and compile-time memory pressure are concerns for this generated table region.

## Unresolved Cross-Chunk References

- The declaration start of `multipliers1_binary128[]` is before this chunk at line `84609`; earlier chunks are needed to confirm the table's first entries, intended exponent span, and full length.
- `multipliers2_binary128[]` continues after line `104732`; later chunks are needed to confirm its full length and closing boundary.
- The associated `breakpoints_binary128[]`, `exponents_binary128[]`, and any `coefflimits_binary128[]` definitions are outside this chunk and are needed to validate index alignment.
- The concrete conversion functions that consume these tables are outside this chunk around lines `145099`, `145239`, and `145374`; their exact API variants and preprocessor wrappers require the later function-body chunks.
- The generation source or script for these constants is not visible here. Without it, mathematical validation of the reciprocal multipliers cannot be performed from this chunk alone.


### chunk_ee836838d9b5_0018 lines 104733-109813

# Chunk Research: chunk_ee836838d9b5_0018

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: `104733-109813`

## Scope

This chunk is data, not executable code. It is a middle segment of the file-local table:

- `static const UINT256 multipliers2_binary128[]`, declared at line `104425`.
- The chunk starts inside an entry that began at line `104732`; line `104733` supplies the last two 64-bit words of that split `UINT256` initializer.
- The chunk ends at line `109813` inside the same table, with the table continuing at line `109814`.

Counting initializer openings visible from the table declaration, this slice covers the tail of table entry index `154` and complete entries through approximately index `2693` of `multipliers2_binary128[]`. The full table length is outside this chunk; a local count from line `104425` to the next table start suggests `10596` entries total, but this chunk alone cannot validate the declaration boundary or consumer range.

## APIs And Data Structures

No functions, macros, or public APIs are defined in this line range. The only API-relevant surface is internal static lookup data:

- `multipliers2_binary128[]`: file-local immutable table of `UINT256` reciprocal multiplier constants.
- `UINT256`: a 256-bit multiword integer aggregate initialized as four `unsigned long long` words, formatted as `{{w0, w1, w2, w3}}`.

The table is part of the decimal-to-binary128 conversion data family. Nearby and downstream code uses companion tables `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers1_binary128[]` for the same decimal exponent index.

## Control Flow

There is no runtime control flow in this chunk. Runtime behavior appears when later conversion functions consume this table:

- BID decimal input is unpacked into sign, decimal exponent, normalized coefficient, and a normalization correction `k`.
- The conversion code clamps very small decimal exponents, computes a provisional output exponent, and loads `m_min = (breakpoints_binary128 + 5000)[e]`.
- If the normalized coefficient is greater than `m_min`, consumers select `r = (multipliers2_binary128 + 5000)[e]` and increment `e_out`.
- The selected `UINT256` multiplier is passed to `__mul_128x256_to_384`, then the 384-bit product is shifted, rounded with round/sticky words, checked for underflow/overflow, and packaged as binary128.

Visible downstream consumers include `bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128`, which select `multipliers2_binary128` around lines `145101`, `145241`, and `145376`.

## State And Invariants

The chunk contributes immutable static program state:

- Every visible value is a compile-time `ull` literal.
- Entry order is semantically significant because consumers address the array by decimal exponent offset: `(multipliers2_binary128 + 5000)[e]`.
- Each `multipliers2_binary128[i]` must remain aligned with `breakpoints_binary128[i]`, `exponents_binary128[i]`, and `multipliers1_binary128[i]`.
- The split entry at the chunk start depends on line `104732` from the previous chunk for its first two words.
- The final visible entry at lines `109812-109813` is complete, but the table itself continues in the next chunk.

This table is read-only and has no direct mutation or lazy initialization.

## Dependencies

This data depends on the libbid multiword integer model and on downstream conversion helpers:

- Types: `UINT64`, `UINT128`, `UINT256`, and `UINT384`.
- Companion binary128 tables: `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers1_binary128[]`.
- Selection and arithmetic helpers: `le128`, `sll128_short`, `__mul_128x256_to_384`, and `srl256`.
- Rounding and exception infrastructure used after multiplication: `roundbound_128[]`, rounding-mode macros, `INEXACT_EXCEPTION`, `UNDERFLOW_EXCEPTION`, and `OVERFLOW_EXCEPTION`.
- Binary128 result helpers such as `return_binary128`, `return_binary128_ovf`, `return_binary128_zero`, `return_binary128_inf`, and `return_binary128_nan`.

## Risks

- Any incorrect 64-bit limb silently corrupts decimal-to-binary128 conversion for the exponent slot mapped to that array index.
- Insertions, deletions, or reordering in this table would desynchronize it from breakpoints and exponent estimates while still compiling.
- The range boundary starts mid-entry, which makes chunk-local validation easy to get wrong unless the previous chunk is considered.
- The constants are generated-looking; visual inspection is not enough to prove reciprocal accuracy or rounding safety.
- Word-order assumptions are implicit in the `UINT256` representation. A mismatch between initializer limb order and arithmetic helper expectations would affect all consumers.
- Because the table is very large static data, accidental duplication or type widening could increase object size significantly.

## Unresolved Cross-Chunk References

- The declaration and first `154` entries of `multipliers2_binary128[]` are before this chunk, with the first visible entry split across line `104732`.
- The rest of `multipliers2_binary128[]` continues after line `109813`; later chunks are needed to verify the closing boundary and full table length.
- The associated `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers1_binary128[]` definitions are outside this chunk and are required to validate index alignment.
- The consuming conversion bodies are outside this chunk, chiefly around `bid32_to_binary128`, `bid64_to_binary128`, and `bid128_to_binary128`.
- The generator or proof source for these reciprocal constants is not visible here, so mathematical validation of the table contents remains unresolved.


### chunk_1dd0a98c79bf_0019 lines 109814-114901

# Chunk Research: chunk_1dd0a98c79bf_0019

Source: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`, lines 109814-114901.

## Scope

This chunk is a middle slice of the large file-scope constant table `static const UINT256 multipliers2_binary128[]`, whose declaration starts at line 104425 and continues past this chunk until line 124239. The requested range contains only table initializer data: rows of four `UINT64` limbs wrapped as `UINT256` values. There are no function bodies, branches, local variables, or preprocessor definitions inside the chunk itself.

The chunk begins at a table-entry boundary and appears to cover complete `multipliers2_binary128` entries with array-relative indices 2694 through 5264, plus the first line of the next entry at line 114901. That last visible entry is unresolved in this chunk because its remaining limbs and closing braces are on following lines outside the requested range.

## APIs And Data Shape

The exposed object for this chunk is the surrounding internal table:

```c
static const UINT256 multipliers2_binary128[] = { ... };
```

Each visible row initializes one 256-bit unsigned integer as four 64-bit limbs:

```c
{{lo0, lo1, lo2, hi3}}
```

The local arithmetic macros in this file treat `UINT256.w[0]` as the low-order limb and `w[3]` as the high-order limb. This is important because these constants are later consumed as reciprocal multipliers for 128-by-256-bit multiplication.

The table is file-local (`static`) and immutable (`const`). It is not an exported libgcc API, but it is part of the implementation contract for decimal BID to IEEE binary128 conversion.

## Control Flow

There is no executable control flow in lines 109814-114901. Control flow enters this data indirectly through the conversion routines later in the file:

- `bid32_to_binary128`
- `bid64_to_binary128`
- `bid128_to_binary128`

Those functions unpack a BID decimal input, clamp very small decimal exponents to `-5000`, look up a breakpoint and output exponent, then choose either `multipliers1_binary128` or `multipliers2_binary128`. The `multipliers2_binary128` path is selected when the input coefficient is greater than the matching `breakpoints_binary128` value; the code also increments the provisional binary exponent in that case.

The chosen 256-bit reciprocal multiplier is then passed to `__mul_128x256_to_384`, after which the product words drive underflow adjustment, rounding, sticky-bit checks, overflow handling, and final `return_binary128(...)` packing.

## State And Invariants

The visible state is read-only numeric data. Its correctness depends on several table-wide invariants that cannot be proven from this chunk alone:

- `multipliers2_binary128` must stay index-aligned with `breakpoints_binary128`, `exponents_binary128`, and `multipliers1_binary128`.
- Consumer code indexes the binary128 tables as `(table + 5000)[e]`, so this table must contain the full exponent domain expected after exponent clamping.
- Each `UINT256` limb sequence must use the same low-to-high word order expected by `__mul_128x256_to_384`.
- The constants must be generated with enough precision for correct binary128 rounding when paired with round/sticky-word tests.

The chunk is pure data and has no mutable global state, allocation, I/O, exception flags, or direct dependence on runtime environment.

## Dependencies

Visible and inferred dependencies include:

- `UINT256` from `bid_internal.h`.
- The adjacent `breakpoints_binary128[]`, `exponents_binary128[]`, and `multipliers1_binary128[]` tables.
- Internal comparison and arithmetic helpers such as `le128`, `__mul_128x256_to_384`, `srl128`, and `srl256` used by the consumers.
- Binary128 packing helpers/macros such as `return_binary128`, `return_binary128_ovf`, and unpacking macros for BID inputs.
- IEEE rounding mode and exception-flag plumbing in the conversion routines, especially inexact/underflow/overflow behavior after multiplication.

## Risks

The main risk is silent numeric misrounding. A single incorrect limb, missing row, duplicate row, or row-order shift in this table could make conversions choose a bad reciprocal multiplier for a decimal exponent interval. Because the table entries are opaque generated constants, local code review cannot validate their mathematical correctness without a generator, independent reference implementation, or exhaustive/targeted conversion tests.

Index alignment is another major risk. The consumer expression `(multipliers2_binary128 + 5000)[e]` assumes this table has exactly the same indexing model as `breakpoints_binary128` and `exponents_binary128`. Adding or deleting one initializer in this chunk would corrupt all later exponent mappings while still producing syntactically valid C.

The requested line range ends at line 114901 in the middle of a table entry. Any merged analysis must join this chunk with the following chunk before counting complete rows or validating initializer syntax around that boundary.

## Unresolved Cross-Chunk References

- The declaration header for `multipliers2_binary128[]` is before this chunk at line 104425.
- The table continuation and closing brace are after this chunk, ending near line 124239.
- The matching `multipliers1_binary128[]` table is before this chunk.
- The binary128 consumers are after the table region near lines 145031-145445.
- The generation method or proof for these reciprocal constants is not visible in this chunk.


### chunk_118d4f345441_0020 lines 114902-119980

# Chunk Research: chunk_118d4f345441_0020

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 114902-119980

## Scope

This chunk is a middle slice of the static constant initializer for `multipliers2_binary128[]`, declared earlier at line 104425 as `static const UINT256 multipliers2_binary128[]`. The chunk contains only precomputed `UINT256` table entries, each represented as four `ull` limbs inside nested aggregate braces. It starts at the tail of an entry whose first two limbs are on lines 114901-114902 just outside/at the requested boundary and ends on a complete entry at lines 119979-119980, with the table continuing after this chunk.

The table as a whole has 9934 entries in this source file. Within the full `multipliers2_binary128[]` initializer, this requested line range covers the continuation of entry 5266, entries 5267 through 7804, and entry 7805 ending at line 119980.

## APIs

- `multipliers2_binary128[]` is a file-local `static const UINT256` lookup table. It is not an externally callable API, but it is part of the internal conversion data used by binary/decimal conversion routines.
- The visible aggregate shape depends on the `UINT256` type layout, whose `.w[0]` through `.w[3]` limbs are consumed later by multi-precision arithmetic macros/functions.
- The only direct visible consumer found later in the file is `bid128_to_binary128`, which selects `r = (multipliers2_binary128 + 5000)[e]` when the decimal coefficient is above the selected binary128 breakpoint.

## Control Flow

There is no executable control flow inside this chunk. At compile time, the C initializer emits read-only table data into the translation unit.

Runtime control flow involving this data occurs outside the chunk:

1. `bid128_to_binary128` unpacks a BID decimal128 input with `unpack_bid128`.
2. It clamps very small decimal exponents to `-5000` and rejects trivially overflowing decimal exponents `e >= 4933`.
3. It looks up `m_min = (breakpoints_binary128 + 5000)[e]` and `e_out = (exponents_binary128 + 5000)[e] - k`.
4. If the shifted coefficient is at or below `m_min`, the routine uses `multipliers1_binary128`; otherwise it uses `multipliers2_binary128` and increments `e_out`.
5. The chosen `UINT256` reciprocal multiplier is multiplied by the shifted 128-bit coefficient via `__mul_128x256_to_384`, after which the product is rounded and packed as a binary128 result.

The table indexing convention means source entries correspond to exponent-domain slots after the `+5000` pointer offset, but this chunk alone does not label individual entries with their decimal exponent values.

## State

- The chunk defines immutable static state. No writes, mutations, or lazy initialization occur in the visible range.
- Each logical entry is a 256-bit unsigned constant split into four 64-bit limbs. The ordering is the same aggregate order used by `UINT256` and later accessed through `.w[]`.
- The chunk is position-sensitive. Since callers index the table arithmetically, inserting, deleting, reordering, or corrupting any entry would silently change conversion results for a range of decimal exponents.
- The requested range cuts through table state rather than through declaration boundaries. The first logical entry is only partially visible because its first two limbs are on line 114901, immediately before the requested range.

## Dependencies

- Depends on local multi-precision typedefs/structs such as `UINT256`, plus the `UINT64`-sized `ull` constants accepted by the compiler.
- Paired with sibling binary128 tables:
  - `breakpoints_binary128[]` starting at line 64736.
  - `exponents_binary128[]` starting at line 74673.
  - `multipliers1_binary128[]` starting at line 84609.
  - `multipliers2_binary128[]` starting at line 104425, of which this chunk is a middle data segment.
- Runtime consumers depend on helper predicates and arithmetic routines/macros including `le128`, `lt128`, `sll128_short`, `srl256`, `__mul_128x256_to_384`, and binary128 packing/exception helpers.
- `bid128_to_binary128` also depends on rounding state through `rnd_mode`, `roundbound_128[]`, and exception flag storage `pfpsf`; this table feeds the significand product that later determines those rounding and inexact/underflow decisions.

## Risks

- Table integrity is the main risk. The values appear generated, not hand-derived. Any transcription error, missing brace, missing comma, limb order change, or off-by-one entry shift would compile but could produce wrong binary128 rounding for affected decimal128 inputs.
- The line range begins mid-entry. Research or automated tooling that treats the chunk start as an entry boundary would miscount entries and misattribute the first visible pair of limbs.
- Indexing is range-sensitive. `bid128_to_binary128` indexes `(multipliers2_binary128 + 5000)[e]`, after clamping `e <= -5000` and rejecting `e >= 4933`. The table must remain at least as wide as that supported exponent span and aligned with the corresponding breakpoint/exponent tables.
- The constants are unsigned 64-bit literals. Porting or formatting changes must preserve the `ull` suffixes and the exact decimal literal values to avoid truncation or signed-overflow diagnostics on some hosts.
- Because the table is file-local static data, ordinary unit tests may only detect errors indirectly through conversion result mismatches. There are no local invariants or runtime checks in this chunk.

## Unresolved Cross-Chunk References

- The declaration line, opening entries, and table name are outside the requested range at line 104425 and following. This chunk must be merged with earlier chunks to reconstruct the full initializer.
- The table continues after line 119980 and closes at line 124239. The end of the initializer and any following table declarations are outside this chunk.
- The algorithm or generator used to produce these reciprocal multiplier constants is not visible in this range. Verifying numeric correctness requires either an external generator/specification or cross-checking conversion behavior.
- The exact mapping from the covered entries to decimal exponent values depends on the full table index count and the `+5000` indexing convention in `bid128_to_binary128`; this chunk can identify the visible entry span but not independently validate every exponent-to-entry relationship.
- The analogous `multipliers1_binary128[]`, `breakpoints_binary128[]`, and `exponents_binary128[]` chunks define the paired decision boundary and alternate multiplier path. Correct behavior depends on all four tables staying synchronized.


### chunk_c138a768016b_0021 lines 119981-125724

# Chunk Research: chunk_c138a768016b_0021

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 119981-125724

## Scope

This chunk is a static lookup-table segment inside the BID/binary decimal conversion implementation. It starts in the middle of the `multipliers2_binary128` initializer, finishes that table, then begins the lookup tables used by conversions from binary floating-point formats to BID decimal32: `breakpoints_bid32`, `exponents_bid32`, and the beginning of `multipliers1_bid32`.

## APIs and Data Exposed

- Continues `static const UINT256 multipliers2_binary128[]`, whose declaration is outside this chunk at line 104425. The chunk contains only data rows until the table closes at line 124239.
- Defines `static const UINT128 breakpoints_bid32[]` at line 124243. The first 25 entries are zero sentinels, followed by 128-bit breakpoint constants.
- Defines `static const int exponents_bid32[]` at line 124907. Initial entries are `-1`, then the table maps binary exponent positions to decimal32 output exponents from `0` through at least `191` in this chunk.
- Defines `static const UINT256 multipliers1_bid32[]` at line 125571. This chunk contains the zero sentinel prefix and the first nonzero reciprocal multiplier entries, but the table continues past the requested end line.

These are file-local `static const` tables, not exported symbols. Their externally visible effect is through conversion functions later in this same source file, especially `binary32_to_bid32`, `binary64_to_bid32`, `binary80_to_bid32`, and `binary128_to_bid32`.

## Control Flow

There is no executable control flow in this line range. The chunk contributes precomputed constants consumed by later conversion control flow:

- Later binary-to-decimal32 functions clamp very small binary exponents to `-450`.
- They index BID32 tables with `(table + 450)[e]`, making the table row for `e == -450` the first logical conversion row.
- The conversion logic compares the unpacked binary significand against `breakpoints_bid32` to choose between `multipliers1_bid32` and `multipliers2_bid32`.
- `exponents_bid32` supplies the provisional BID decimal exponent, and choosing `multipliers2_bid32` increments that exponent by one.
- The selected 256-bit reciprocal multiplier feeds `__mul_128x256_to_384`, after which later code rounds using `roundbound_128`.

## State and Invariants

- All state here is compile-time immutable data. There is no mutable global state, allocation, synchronization, or I/O.
- Table alignment is the critical invariant. `breakpoints_bid32`, `exponents_bid32`, `multipliers1_bid32`, and `multipliers2_bid32` must have matching logical entries for each supported exponent index addressed as `(table + 450)[e]`.
- The zero and `-1` prefixes are intentional sentinel or unused slots before the meaningful exponent range.
- `UINT128` and `UINT256` lane ordering must match the multiword integer helper macros and functions used elsewhere in the file. The numeric constants are written as low-to-high `w[]` initializers according to the local struct layout.
- The tail of `multipliers2_binary128` in this chunk must remain exactly aligned with `breakpoints_binary128` and `exponents_binary128` from earlier table definitions.

## Dependencies

- Depends on local fixed-width aggregate types `UINT128` and `UINT256`.
- The BID32 tables are consumed by later conversion code using helpers/macros including `le128`, `__mul_128x256_to_384`, `roundbound_128`, and `return_bid32`.
- The completed `multipliers2_binary128` table is part of the binary128-to-decimal conversion path, used with the earlier binary128 breakpoint/exponent/multiplier tables.
- The data assumes the surrounding file's table generation algorithm and IEEE/BID format constants, including decimal32 coefficient limits and exponent bias conventions used outside this chunk.

## Risks

- Off-by-one table edits are high risk. A missing or extra row would silently shift every later exponent mapping and produce incorrect decimal conversions.
- Because the table is split across chunks, reviewing only this range cannot prove total table length or cross-table alignment.
- The dense constants are not self-verifying. Manual edits are error-prone and should be validated against generated references or exhaustive/conformance conversion tests.
- The `multipliers1_bid32` initializer is incomplete at line 125724, so syntax and full semantic validity depend on the following chunk.
- Portability depends on exact 64-bit unsigned literal handling and the local aggregate layout; changing type definitions would affect interpretation of every table row.

## Unresolved Cross-Chunk References

- The declaration and early rows of `multipliers2_binary128` are before this chunk; this chunk only closes that table.
- The remaining rows and closing brace for `multipliers1_bid32` are after this chunk.
- `multipliers2_bid32` and `coefflimits_bid32`, needed for the complete BID32 conversion table set, are declared after this chunk.
- The conversion functions that consume these tables begin much later, around the binary-to-BID32 routines, and are outside this chunk.
- The generation source or proof for these constants is not visible in this chunk.


### chunk_8ef733a7b860_0022 lines 125725-133418

# Chunk Research: chunk_8ef733a7b860_0022

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 125725-133418

## Scope and Role

This chunk is almost entirely static lookup data for binary floating-point to BID decimal conversion. It starts in the middle of the `multipliers1_bid32` table, closes that table, defines all of `multipliers2_bid32`, defines `coefflimits_bid32`, defines all of `breakpoints_bid64` and `exponents_bid64`, and starts `multipliers1_bid64`.

The chunk contains no executable function bodies. Its role is to provide precomputed thresholds, decimal exponents, coefficient limits, and 256-bit reciprocal multipliers used later by `binary*_to_bid32` and `binary*_to_bid64` conversion routines.

## Visible APIs and Data

- The visible tail of `multipliers1_bid32` covers lines 125725-126719 and is a continuation from the previous chunk. It is a `static const UINT256` table, so the table name and first entries are outside this requested range.
- `multipliers2_bid32` is defined at lines 126721-127899 with 662 visible `UINT256` entries. It is selected when a binary input coefficient is greater than the BID32 breakpoint for the clamped binary exponent.
- `coefflimits_bid32` is defined at lines 127901-127953 with 49 `UINT128` entries. It starts with `{10000000, 0}`, then decreasing limits such as `2000000`, `400000`, through `1`, followed by zero entries.
- `breakpoints_bid64` is defined at lines 127954-130559 with 2605 `UINT128` entries. The initial entries are zero, then the table holds 128-bit coefficient breakpoints for deciding between two adjacent decimal exponent bins.
- `exponents_bid64` is defined at lines 130561-133166 with 2605 integer entries. It starts with repeated `-1` values and rises through visible values ending at `767`.
- `multipliers1_bid64` starts at line 133168 and continues beyond the chunk. Lines 133168-133418 include 154 visible `UINT256` entries, beginning with many zero entries and then nonzero 256-bit reciprocal multipliers.

## Control Flow

There is no local branch or function control flow in this chunk. The control flow is table-driven in later conversion functions:

- BID32 conversions clamp `e` to at least `-450`, then use `(breakpoints_bid32 + 450)[e]`, `(exponents_bid32 + 450)[e]`, and either `(multipliers1_bid32 + 450)[e]` or `(multipliers2_bid32 + 450)[e]`.
- BID64 conversions clamp `e` to at least `-1437`, then use `(breakpoints_bid64 + 1437)[e]`, `(exponents_bid64 + 1437)[e]`, and either `(multipliers1_bid64 + 1437)[e]` or `(multipliers2_bid64 + 1437)[e]`.
- The later code compares the unpacked binary coefficient `c` against `m_min`. If `c <= m_min`, it uses a `multipliers1_*` entry; otherwise it uses the matching `multipliers2_*` entry and increments the decimal output exponent.
- The selected `UINT256` multiplier is multiplied with a `UINT128` coefficient through `__mul_128x256_to_384`, after which the high product word becomes the provisional decimal coefficient and lower words feed round/sticky tests.
- `coefflimits_bid32[a]` is used before the general reciprocal path for exact small BID32 cases where `a = -(e + t)` and `a <= 48`.

## State and Invariants

- All state here is immutable file-local data: `static const` arrays of `UINT128`, `UINT256`, and `int`.
- The arrays are indexed with signed exponent offsets. Correctness depends on exact alignment between `breakpoints_*`, `exponents_*`, `multipliers1_*`, and `multipliers2_*` for every valid shifted index.
- `UINT128` and `UINT256` layout comes from `bid_functions.h`; the initializer order is low-to-high limbs in the `.w[]` storage used by BID arithmetic macros.
- The BID64 tables in this chunk appear sized for the `+1437` offset used by later `binary*_to_bid64` functions. Any row insertion, deletion, or regeneration mismatch would silently corrupt exponent selection.
- `coefflimits_bid32` intentionally has meaningful small values only for early powers and then zeros. This matches the later exact-case logic, where larger `a` values cannot fit within the BID32 coefficient range.

## Dependencies

- Type dependencies: `UINT128`, `UINT256`, and `UINT384` definitions from libbid headers, primarily `bid_functions.h`.
- Arithmetic dependencies in consumers: `le128`, `lt128`, `srl128`, `__mul_128x128_low`, `__mul_128x256_to_384`, `power_five`, and `roundbound_128`.
- Packaging and exception dependencies in consumers: `return_bid32`, `return_bid64`, `return_bid32_ovf`, BID exception flags, and rounding-mode handling.
- Neighboring table dependencies: `breakpoints_bid32` and `exponents_bid32` are defined before this chunk; `multipliers2_bid64` is defined after this chunk.

## Risks

- The chunk boundary splits tables. The first visible lines are not self-contained because they are the tail of `multipliers1_bid32`; the last visible lines are not self-contained because they begin `multipliers1_bid64`.
- The data is generated-looking and has no inline formula or checksum. Manual edits are high risk because off-by-one row shifts compile cleanly but change decimal conversion results.
- The table lengths are coupled to hard-coded offsets (`450` and `1437`) and clamp values in later code. Changing exponent ranges requires regenerating all paired breakpoint, exponent, and multiplier tables together.
- Endianness assumptions are abstracted through limb arrays, but the initializer limb order must match the arithmetic macros. Reordering limbs would break reciprocal multiplication without type errors.
- Many initial zero rows in BID64 breakpoint and multiplier tables are intentional for clamped underflow/low-exponent behavior. Removing them as apparent redundancy would break index alignment.

## Unresolved Cross-Chunk References

- The start, declared name, and early rows of `multipliers1_bid32` are in the previous chunk.
- The remainder of `multipliers1_bid64` and all of `multipliers2_bid64` are after this chunk.
- The exact generation method for these constants is not visible in this chunk.
- The consuming conversion functions are later in the file, notably `binary32_to_bid32`, `binary64_to_bid32`, `binary80_to_bid32`, `binary128_to_bid32`, and the corresponding `*_to_bid64` functions.
- The BID32 breakpoint and exponent tables used alongside the visible BID32 multipliers are earlier than this chunk.


### chunk_d29e6400bf01_0023 lines 133419-138526

# Chunk Research: chunk_d29e6400bf01_0023

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`
Line range: 133419-138526

## Scope

This chunk is entirely static lookup data for BID binary-to-decimal conversion. It starts in the tail of `static const UINT256 multipliers1_bid64[]`, which begins before the chunk at line 133168, includes the end of that array at lines 138139-138140, then begins `static const UINT256 multipliers2_bid64[]` at lines 138142-138143 and continues its initial entries through the chunk end at line 138526. The chunk contains no complete functions and no executable statements outside aggregate initializers.

## APIs and Data Defined

- `multipliers1_bid64[]`: A file-local `static const UINT256` table whose final portion is visible in this chunk. Each entry is a four-limb unsigned 256-bit constant written as nested `{{...}}` initializer data with `ull` limbs.
- `multipliers2_bid64[]`: A file-local `static const UINT256` table declared at line 138142. This chunk contains the declaration and early/middle initializer entries, but the array continues after line 138526.
- Both tables use the `UINT256` representation defined elsewhere in libbid, with limbs stored in the `.w[]` layout consumed by multi-precision multiplication helpers.

These arrays are not public API: they have internal linkage and are accessed only by later code in this translation unit.

## Control Flow

There is no local runtime control flow in this chunk. Runtime control flow involving this data appears later in the file: conversion routines compare the normalized binary significand against `breakpoints_bid64`, choose either `multipliers1_bid64` or `multipliers2_bid64`, optionally increment the output decimal exponent, and feed the selected `UINT256` reciprocal multiplier into `__mul_128x256_to_384`.

Visible later call sites index these arrays as `(multipliers1_bid64 + 1437)[e]` or `(multipliers2_bid64 + 1437)[e]` after clamping very small exponents with `if (e <= -1437) e = -1437`. The table choice is made by comparing `c` to `m_min = (breakpoints_bid64 + 1437)[e]`; if `c <= m_min`, `multipliers1_bid64` is used, otherwise `multipliers2_bid64` is used and `e_out` is incremented.

## State and Invariants

- State is immutable process-wide constant data in read-only storage.
- Entry order is semantically significant. The consumers assume the same exponent-offset indexing convention as `breakpoints_bid64` and `exponents_bid64`, using an offset of `1437`.
- The two multiplier tables must stay aligned with each other and with adjacent exponent/breakpoint tables. A single added, removed, or transposed entry can silently corrupt decimal conversion and rounding.
- `multipliers1_bid64` is closed within this chunk; `multipliers2_bid64` is only partially present here and remains open past the requested line range.

## Dependencies

- Depends on the `UINT256` typedef/struct and the limb ordering used by libbid multi-precision arithmetic.
- Downstream consumers depend on `le128`, `__mul_128x256_to_384`, `roundbound_128`, `breakpoints_bid64`, `exponents_bid64`, BID exception flags, and BID result constructors such as `return_bid64` and `return_bid64_ovf`.
- The numeric contents are generated or precomputed reciprocal multiplier constants for bid64 conversion. Their mathematical relationship is not derivable from this chunk alone, but later conversion code treats them as exact table data.

## Risks

- Boundary risk: the chunk starts mid-array and ends mid-array. Reviewing or editing this region without adjacent chunks can miss the declarations, the closing brace for `multipliers2_bid64`, and the full expected entry count.
- Indexing risk: later code uses pointer-offset indexing with negative and positive `e` values. The valid exponent range and the required table length are enforced by surrounding conversion logic, not by the table declarations here.
- Correctness risk: constants are large decimal literals with no local validation. Typographical changes compile cleanly but can produce incorrect conversion, rounding, overflow, or underflow behavior.
- Portability risk is low for modern GCC targets but still tied to `ull` being at least 64 bits and to the libbid `UINT256` limb layout matching these initializer values.

## Unresolved Cross-Chunk References

- The beginning of `multipliers1_bid64[]` and its declaration are before this chunk at line 133168.
- The remainder and closing brace of `multipliers2_bid64[]` are after line 138526.
- The table consumers are later in the file around lines 146180-146188, 146340-146348, 146500-146508, and 146658-146666.
- The definitions of `UINT256`, `breakpoints_bid64`, `exponents_bid64`, `coefflimits_bid64`, `power_five`, and the multi-precision arithmetic helpers are outside this chunk.


### chunk_aa9a50cd2f4a_0024 lines 138527-143919

# Chunk Research: chunk_aa9a50cd2f4a_0024

Source path: `sources/gcc/libgcc/config/libbid/bid_binarydecimal.c`  
Line range: 138527-143919

## Scope

This chunk begins inside the large `static const UINT256 multipliers2_bid64[]` initializer and carries that table to completion. It then defines coefficient-limit tables for BID64 and BID128 conversions, defines bipartite lookup tables used for conversion to BID128, and starts the `bid32_to_binary32` entry point. The chunk ends in the middle of the `bid32_to_binary32` underflow-path commentary, so the function's rounding, packaging, and final return path are outside this chunk.

## APIs and Data Definitions

- Tail of `multipliers2_bid64[]`, visible from line 138527 through its closing brace at line 143175. The declaration starts earlier at line 138142, outside the requested range. Each element is a `UINT256` four-limb unsigned constant used as a second-choice reciprocal/multiplier table for BID64-related conversion logic elsewhere in the file.
- `static const UINT128 coefflimits_bid64[]` at lines 143177-143226. This 49-entry table starts with `10^16` and then descending threshold-like integer constants down to `4`, followed by zero-filled entries. Later code in this source indexes it for BID64 coefficient-limit checks.
- `static const UINT128 coefflimits_bid128[]` at lines 143230-143280. This table contains BID128 coefficient-limit constants, beginning with two-limb values and ending at small one-limb limits down to `2`.
- `static const UINT256 outertable_sig[]` at lines 143286-143446. The nearby comment says these are bipartite tables for conversion to BID128, chosen because a single-table approach would be very large and because BID128 conversion avoids overflow/underflow in that path.
- `static const UINT256 innertable_sig[]` at lines 143448-143649. This is the companion signature table for the bipartite BID128 conversion scheme. Early entries are dense four-limb `UINT256` constants; later entries include powers/scaled values with many zero low limbs.
- `static const int outertable_exp[]` at lines 143651-143731. This exponent table aligns with `outertable_sig[]`; values run from `-16839` to `16753`.
- `static const int innertable_exp[]` at lines 143733-143861. This exponent table aligns with `innertable_sig[]`; values run from `-468` to `-46`.
- `bid32_to_binary32` starts at lines 143865-143919. The API shape is conditional:
  - Under `DECIMAL_CALL_BY_REFERENCE`, it is `void bid32_to_binary32(float *pres, UINT32 *px, ...)` and loads `UINT32 x = *px`.
  - Otherwise it returns `float` directly as `float bid32_to_binary32(UINT32 x, ...)`.
  - Rounding, exception flags, masks, and exception-info parameters are supplied through the local libbid parameter macros.

## Control Flow

Most of the chunk is static data and has no runtime control flow. The only executable control flow visible is the start of `bid32_to_binary32`:

1. The function chooses call-by-reference or return-by-value ABI at compile time.
2. It declares local conversion state: `c_prov`, a 128-bit coefficient `c`, breakpoint minimum `m_min`, sign/exponent/precision variables `s`, `e`, `k`, `e_out`, a `UINT256 r` multiplier, and a `UINT384 z` product accumulator.
3. For call-by-reference builds with non-global rounding, it copies `*prnd_mode` into local `rnd_mode`.
4. It calls `unpack_bid32(x, s, e, k, c.w[1], ...)`. The unpack macro/function handles decimal unpacking and returns early through `return_binary32_zero(s)`, `return_binary32_inf(s)`, or `return_binary32_nan` for special values.
5. For finite nonzero values, it normalizes the coefficient into the high half of `c`: `c.w[1] <<= 25`, `c.w[0] = 0`, and adjusts `k += 89`. The comments describe this as correcting the coefficient into the range `2^112 <= c < 2^113`, with an exponent correction of `113 - 24 = 89`.
6. It performs a trivial binary32 overflow guard: if decimal exponent `e >= 39`, it sets `OVERFLOW_EXCEPTION | INEXACT_EXCEPTION` in `*pfpsf` and returns a binary32 overflow value with sign `s`.
7. The chunk then begins the matching trivial-underflow explanation. The actual branch and later reciprocal multiplication/rounding logic continue beyond line 143919.

## State and Side Effects

- The table definitions are immutable file-scope `static const` state. They contribute to the compiled object but are not mutated at runtime.
- `bid32_to_binary32` mutates only local conversion variables in the visible portion, except for floating-point status flags through `*pfpsf` on the visible overflow path.
- Special-value handling in `unpack_bid32` can return from the function before the visible normalization/overflow code runs. The concrete return mechanics are hidden behind macros that also account for the configured ABI.
- In call-by-reference builds, the result destination `pres` is part of the function signature, but no write to `pres` is visible before the chunk ends.

## Dependencies

- Integer and aggregate types: `UINT32`, `UINT64`, `UINT128`, `UINT256`, and `UINT384`.
- Configuration macros: `DECIMAL_CALL_BY_REFERENCE`, `DECIMAL_GLOBAL_ROUNDING`, `_RND_MODE_PARAM`, `_EXC_FLAGS_PARAM`, `_EXC_MASKS_PARAM`, and `_EXC_INFO_PARAM`.
- Rounding/status symbols and state: `_IDEC_round`, `rnd_mode`, `prnd_mode`, `pfpsf`, `OVERFLOW_EXCEPTION`, and `INEXACT_EXCEPTION`.
- Conversion helpers/macros visible in use: `unpack_bid32`, `return_binary32_zero`, `return_binary32_inf`, `return_binary32_nan`, and `return_binary32_ovf`.
- Tables defined earlier or later in the file are cross-referenced by surrounding conversion routines. `coefflimits_bid64` and `coefflimits_bid128` are indexed later by BID-to-binary conversion code; `outertable_*` and `innertable_*` are intended for BID128 conversion table decomposition; the partially visible `multipliers2_bid64` declaration depends on the declaration header before this chunk.

## Risks and Edge Cases

- The chunk starts in the middle of `multipliers2_bid64[]`. Any isolated edit or regeneration of this chunk must preserve the exact initializer continuity with the previous chunk; a missing comma, brace, or array element would corrupt the table.
- The large constant tables are precision-critical. They likely encode reciprocal multipliers, coefficient limits, and exponent decompositions; single-limb transcription errors can cause rare but severe conversion misrounding.
- The table families must stay index-aligned. In particular, `outertable_sig[]` must correspond to `outertable_exp[]`, and `innertable_sig[]` must correspond to `innertable_exp[]`. The code provides no local runtime bounds or consistency checks.
- `coefflimits_bid64[]` includes many zero entries after the nonzero limits. Later indexing must account for those sentinel/unused slots; using an out-of-contract index can silently compare against zero.
- `bid32_to_binary32` relies on macro-based early returns and status-flag mutation. That makes local control flow non-obvious and ABI-dependent, especially when comparing call-by-reference and return-by-value builds.
- The visible overflow shortcut is intentionally conservative and table-size-driven. If exponent thresholds or the normalization correction `k += 89` are changed without updating table generation assumptions, overflow/underflow boundaries can shift.

## Unresolved Cross-Chunk References

- The declaration and first part of `multipliers2_bid64[]` are before line 138527. This chunk can document its tail but cannot validate the full table length or generation pattern alone.
- Consumers of `multipliers2_bid64[]`, `coefflimits_bid64[]`, `coefflimits_bid128[]`, `outertable_sig[]`, `innertable_sig[]`, `outertable_exp[]`, and `innertable_exp[]` are outside this chunk. Their exact indexing contracts are inferred from names, comments, and later references visible by search, not from local call sites in this range.
- `bid32_to_binary32` continues after line 143919. The actual trivial-underflow branch, breakpoint/multiplier lookup, reciprocal multiply, rounding, exception finalization, and binary32 packaging are not present in this chunk.
- Helper macros/functions such as `unpack_bid32`, `return_binary32_*`, comparison helpers, multiplication helpers, and status-flag macro definitions are outside this range and must be checked in neighboring chunks for exact behavior.


### chunk_283532a6bd1e_0025 lines 143920-147382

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

