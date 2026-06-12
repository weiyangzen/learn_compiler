# Chunk Research: chunk_7c8959d631f6_0030

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 73670-76194

## Scope

This chunk is a middle slice of `POW10_SPLIT_2`, a generated `constexpr uint64_t[][5]` lookup table for LLVM libc's long-double Ryu/float-to-string conversion support. The requested lines contain only numeric initializer rows; there are no declarations, type definitions, functions, preprocessor branches, or comments inside the slice itself.

The chunk covers 2,525 consecutive table rows. Since `POW10_SPLIT_2` starts at line 35960 and its first data row is line 35961, these source lines correspond to table element indices 37,709 through 40,233 inclusive.

## APIs And Data Defined

- The visible API surface is data, not callable code: rows of `POW10_SPLIT_2`.
- Each row has five unsigned integer literals and initializes one `uint64_t[5]` record.
- The table is declared outside this chunk as `constexpr uint64_t POW10_SPLIT_2[][5]`.
- The first four limbs are 64-bit chunks of a precomputed scaled power value. The fifth limb is also stored as `uint64_t` but visible values are much smaller, generally a compact high/shift-related component produced by the table generator.
- The rows are consumed by index `p`, where `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]` in table mode.
- Based on `POW10_OFFSET_2`, this chunk spans the tail of exponent bucket `idx = 85`, all of buckets `86` and `87`, and the beginning of bucket `88`:
  - `idx 85`: offsets 37097-37960, `MIN_BLOCK_2[85] = 360`
  - `idx 86`: offsets 37961-38834, `MIN_BLOCK_2[86] = 364`
  - `idx 87`: offsets 38835-39718, `MIN_BLOCK_2[87] = 368`
  - `idx 88`: offsets 39719-40612, `MIN_BLOCK_2[88] = 372`

## Control Flow

There is no local control flow in this chunk. Runtime behavior is affected indirectly when `float_to_string.h` indexes this table for negative binary exponents in table mode.

The relevant consuming flow visible outside the chunk is:

1. Long-double formatting computes `idx = -exponent / IDX_SIZE`, with `IDX_SIZE = 128` for this constants file.
2. It returns zero early when `block_index < MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It returns zero when `p >= POW10_OFFSET_2[idx + 1]`.
5. Otherwise it loads `val = POW10_SPLIT_2[p]` and uses that value in `mul_shift_mod_1e9`.

This chunk supplies part of step 5 for table indices 37,709-40,233.

## State And Data Effects

- The chunk defines immutable compile-time data only.
- It performs no reads, writes, allocation, synchronization, I/O, or mutation.
- State is represented structurally by row order. The line number and offset are semantically meaningful because callers do positional lookup rather than symbolic lookup per row.
- The chunk's data contributes decimal block extraction for negative powers used while formatting long-double values.
- Rows with leading zero limbs or trailing zero limbs are intentional sparse/high-limb representations and should not be removed or normalized unless the generator and all offsets are updated consistently.

## Dependencies

- Depends on `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`, included near the top of the file.
- Depends on the surrounding constants in this same header:
  - `TABLE_SHIFT_CONST = 120`
  - `IDX_SIZE = 128`
  - `MID_INT_SIZE = 256 + 64`
  - `POW10_OFFSET_2[130]`
  - `MIN_BLOCK_2[130]`
- Runtime consumers are in `sources/llvm-project/libc/src/__support/float_to_string.h`, especially the table-mode negative-exponent path that indexes `POW10_SPLIT_2`.
- Correctness depends on the generator or source data that produced this large constants table; that generator is not visible in the requested slice.
- Neighboring chunks provide the declaration of `POW10_SPLIT_2`, previous and following rows, and the closing brace of the table.

## Risks And Invariants

- Row ordering is an ABI-like invariant for the formatter. Inserting, deleting, or reordering any row changes every later positional lookup unless `POW10_OFFSET_2` is regenerated.
- Each row must contain exactly five `uint64_t`-compatible unsigned literals. A missing literal or extra literal would either fail compilation or corrupt table shape.
- Literal suffixes are consistently unsigned (`u`). Changing signedness or narrowing assumptions could introduce warnings or platform-dependent interpretation for values above signed 64-bit range.
- The chunk starts and ends in the middle of `POW10_SPLIT_2`; validating bucket completeness requires adjacent chunks.
- Off-by-one mistakes in `POW10_OFFSET_2`, `MIN_BLOCK_2`, or chunk row counts can silently return the wrong decimal block for long-double formatting.
- Because this is precomputed numerical data, many wrong values will still compile and may only appear as rare formatting inaccuracies for specific long-double exponents and block indices.
- The consuming code assumes `p` is guarded by `POW10_OFFSET_2[idx + 1]`; any mismatch between offset metadata and actual table length risks out-of-bounds access or incorrect zero-block decisions.

## Unresolved Cross-Chunk References

- The declaration and beginning of `POW10_SPLIT_2` are outside this range at line 35960.
- The table rows immediately before index 37,709, including the start of bucket `idx = 85`, are in earlier chunks.
- The table rows immediately after index 40,233, including the rest of bucket `idx = 88`, are in later chunks.
- The final table extent, closing brace, include guard close, and any total-row validation are outside this chunk.
- The generation process and mathematical proof tying each five-limb value to Ryu long-double conversion are not present in this file slice.
