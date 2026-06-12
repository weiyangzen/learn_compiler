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
