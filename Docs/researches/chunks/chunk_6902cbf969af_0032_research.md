# Chunk Research: chunk_6902cbf969af_0032

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 78718-81239

## Scope

This chunk is a contiguous middle slice of the generated `constexpr uint64_t POW10_SPLIT_2[][5]` initializer. The array is declared earlier at line 35960 and is still open after this chunk, so lines 78718-81239 are data rows only, not a complete declaration.

The covered rows map to `POW10_SPLIT_2` indices 42757 through 45278, inclusive, assuming the first initializer row at line 35961 is index 0. The chunk contains 2,522 initializer rows. Each row has exactly five unsigned integer literals and therefore matches the `uint64_t[5]` table element shape used by the consumer code.

## APIs

This chunk defines no callable APIs, classes, macros, or named constants by itself. Its only API surface is as part of the translation-unit-visible header constant:

`constexpr uint64_t POW10_SPLIT_2[][5]`

Because the array has external header visibility and no namespace wrapper in this file, any include of `ryu_long_double_constants.h` can see the complete table once all chunks are assembled. The table is selected by `float_to_string.h` when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.

## Control Flow

There is no local control flow in this chunk. Runtime behavior enters these rows indirectly through table lookup in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The relevant consumer path is negative decimal block generation:

- `FloatToString` computes a negative exponent index as `idx = -exponent / IDX_SIZE`.
- In table mode, `get_negative_block` rejects blocks before `MIN_BLOCK_2[idx]`.
- It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- It rejects `p >= POW10_OFFSET_2[idx + 1]`.
- Otherwise it loads `val = POW10_SPLIT_2[p]` and passes that 5-limb value to `internal::mul_shift_mod_1e9`.

The same offset family is also used by `is_lowest_block` to decide whether all later fractional blocks are zero, and `MIN_BLOCK_2` is used by `zero_blocks_after_point` under the mega long double table configuration.

## State And Data Shape

The state in this chunk is immutable compile-time data. There are no writes, side effects, lazy initialization paths, or mutable globals.

Each table entry is a packed 320-bit value represented as five little-array-position `uint64_t` limbs. The first four fields commonly span the full 64-bit range. The fifth field is much smaller in this chunk, generally in the low millions, but it is still stored as `uint64_t` because the table element type is uniform.

The chunk starts at:

`{2842968546297174822u, 9697181516704047621u, 7904257634221934425u, 8146816167328936742u, 1146603u}`

and ends at:

`{15881808519359959207u, 14145754176576962257u, 431724087098122991u, 9517608152477695229u, 2163376u}`

Those rows are not semantically meaningful in isolation; their meaning depends on the offset arrays and on the surrounding table order.

## Dependencies

Local type dependencies come from the header prologue outside this chunk:

- `hdr/stdint_proxy.h` supplies fixed-width integer types such as `uint64_t`.
- `<stddef.h>` supplies `size_t` for other constants in the same header.

Indexing dependencies outside this chunk:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

Consumer dependencies outside this file:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header only under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- The table values must fit the `UInt<MID_INT_SIZE>` assignment used by the consumer, with `MID_INT_SIZE` resolving to 320 bits for this long-double mega table.
- `internal::mul_shift_mod_1e9` depends on each row preserving the expected limb order and bit precision.

## Risks

The primary risk is data integrity. A single incorrect literal, missing row, extra row, reordered row, or misplaced comma can silently redirect many later `p` indices to the wrong 320-bit constant. Because `POW10_SPLIT_2` is indexed by offsets computed from `POW10_OFFSET_2` and `MIN_BLOCK_2`, row count and ordering are part of the contract.

This chunk begins and ends in the middle of `POW10_SPLIT_2`, so boundary edits are risky. Line 78718 depends on the previous chunk ending with a comma-separated initializer row, and line 81239 depends on the following chunk continuing the initializer list.

The `u` suffix on very large literals is accepted in context because the target type is `uint64_t`, but the values frequently exceed 32-bit range. Any mechanical regeneration or formatting tool must preserve compile-time unsigned conversion semantics and avoid narrowing through intermediate signed or 32-bit types.

Binary size is an intentional risk of this table family. `float_to_string.h` documents the mega long double table as roughly 5 MB when compiled, trading size for speed.

## Unresolved Cross-Chunk References

The declaration start, include guard, includes, and table constants are outside this chunk. The complete meaning of these rows requires earlier chunks containing `POW10_OFFSET_2`, `MIN_BLOCK_2`, and the start of `POW10_SPLIT_2`.

The array close is outside this chunk. Later chunks must preserve the continuation and final terminator for `POW10_SPLIT_2`; otherwise this chunk is syntactically incomplete.

The generator or proof source for these constants is not visible in this chunk. Validation of numeric correctness requires cross-checking against the generation process, the Ryu Printf algorithm expectations, or existing tests that exercise long double formatting with `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
