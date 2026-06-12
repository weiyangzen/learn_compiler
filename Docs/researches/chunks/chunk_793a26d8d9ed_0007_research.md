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
