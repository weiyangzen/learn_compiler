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
