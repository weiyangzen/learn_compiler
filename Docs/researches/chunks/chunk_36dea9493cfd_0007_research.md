# Chunk Research: chunk_36dea9493cfd_0007

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 15295-17813

## Scope

This chunk is a middle slice of the generated/derived long-double Ryu conversion constants header. It contains only initializer rows inside `constexpr uint64_t POW10_SPLIT[][5]`, which begins at line 59 and continues until line 35958. The requested range does not include a declaration, closing brace, namespace boundary, function, macro, or comment.

The visible rows are table entries for long-double positive-exponent decimal block extraction in the "mega long double table" configuration. Interpreting the first row of `POW10_SPLIT` as row 0 at source line 60, this chunk covers rows 15235-17753 inclusive, for 2519 five-limb entries. Using the visible `POW10_OFFSET[]` index table from the top of the file, those rows span the tail of coarse exponent bucket 83, all of buckets 84 through 89, and the start of bucket 90:

- bucket 83: rows 14924-15283, visible overlap rows 15235-15283.
- bucket 84: rows 15284-15647, fully visible.
- bucket 85: rows 15648-16015, fully visible.
- bucket 86: rows 16016-16387, fully visible.
- bucket 87: rows 16388-16764, fully visible.
- bucket 88: rows 16765-17145, fully visible.
- bucket 89: rows 17146-17530, fully visible.
- bucket 90: rows 17531-17920, visible overlap rows 17531-17753.

## APIs And Data Defined

- No new API symbol starts in this chunk. The chunk contributes data rows to the already-open `POW10_SPLIT` constant array.
- Each source line in the range is one `uint64_t[5]` aggregate initializer such as `{14021115617894888008u, 12267054731081136266u, 4666035930468747835u, 9207731804665699754u, 664644u}` at line 15295.
- Every visible initializer has exactly five unsigned integer literals, matching `POW10_SPLIT[][5]` and the `MID_INT_SIZE = 256 + 64` representation used by the long-double path.
- The literals are raw precomputed limbs. The header gives no per-row names, comments, or semantic tags inside this range; row meaning comes from position in `POW10_SPLIT` and offsets in `POW10_OFFSET[]`.
- The final row in this range is still comma-terminated at line 17813, confirming the array continues into the next chunk.

## Control Flow

There is no executable control flow in this chunk. Control flow is introduced by consumers, principally `sources/llvm-project/libc/src/__support/float_to_string.h`.

In the table-mode long-double positive path, `FloatToString::get_positive_block` computes a coarse index:

- `idx = ceil(exponent / IDX_SIZE)` for nonnegative exponents, with `IDX_SIZE == 128` in this header.
- `pos_exp = idx * IDX_SIZE`.
- `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
- `val` is passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to return a 9-digit block.

This chunk therefore participates only when that computed table position falls between rows 15235 and 17753. The visible rows are reached indirectly through the caller's floating-point exponent and requested decimal block index.

## State And Data Effects

- The chunk has no mutable state, side effects, allocation, I/O, or synchronization.
- It affects program behavior through compile-time constant data embedded in libc when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` includes `ryu_long_double_constants.h`.
- The data controls decimal digit generation for long-double `printf`/formatting paths. A wrong row value can produce incorrect decimal blocks even though compilation succeeds.
- Table row order is stateful in practice: `POW10_OFFSET[idx] + block_index` is positional, so inserting, deleting, reordering, or changing comma structure in this chunk would misalign later lookups.

## Dependencies

- This chunk depends on the header-level declarations outside the requested range: include guard, `hdr/stdint_proxy.h`, `<stddef.h>`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, and the `POW10_OFFSET[]` array.
- `float_to_string.h` includes this file only when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined.
- Runtime consumers depend on `UInt<MID_INT_SIZE>`, `internal::mul_shift_mod_1e9`, exponent/block-index calculations, and the Ryu Printf algorithm implementation in `float_to_string.h`.
- The neighboring `POW10_SPLIT_2` table is not part of this chunk; it services negative-exponent table mode through `POW10_OFFSET_2[]` and `MIN_BLOCK_2[]`.

## Risks And Invariants

- The main invariant is exact numeric fidelity. These constants are algorithmic data, not arbitrary examples; modifying a single limb can create silent conversion errors.
- Every row must remain a five-limb initializer compatible with `uint64_t[5]`. A missing value or extra value would be a compile-time failure; a swapped or mistyped value may only appear as wrong formatted output.
- Positional indexing is fragile. The requested slice begins and ends mid-bucket, so local row counts cannot validate table completeness without adjacent chunks and `POW10_OFFSET[]`.
- Numeric literals use the `u` suffix and rely on conversion to `uint64_t`. Values greater than 32 bits are common; tooling must preserve the full decimal text and not truncate to 32-bit arithmetic.
- The positive table and offset table must agree. In this chunk, visible rows cross bucket boundaries at rows 15284, 15648, 16016, 16388, 16765, 17146, and 17531; any offset drift would make `block_index` select the wrong precomputed power.
- Because this header is huge, formatter or generator changes can produce large binary-size and compile-time effects even when semantics are unchanged.

## Unresolved Cross-Chunk References

- The declaration and opening rows of `POW10_SPLIT` are before this chunk, so this slice is not syntactically meaningful on its own.
- The remainder of bucket 90 and all later `POW10_SPLIT` rows are after this range; bucket 90 is only partially visible here.
- The origin/generator for these constants is not visible in the chunk, so the exact mathematical derivation of each five-limb row must be verified outside this range.
- The formatting entry points and tests that exercise these rows are outside this chunk, mostly through `float_to_string.h` and libc printf/long-double conversion tests.
- The negative-exponent table `POW10_SPLIT_2` begins far later and is not covered here, even though it shares the same limb shape and table-mode constants.
