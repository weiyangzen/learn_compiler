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
