# Chunk Research: chunk_79596af220c3_0021

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 50916-53450

## Scope

This chunk is a middle segment of the `constexpr uint64_t POW10_SPLIT_2[][5]` table in `ryu_long_double_constants.h`. The table declaration begins at line 35960, and its first data row is line 35961, so this slice covers `POW10_SPLIT_2` rows approximately 14955 through 17489 inclusive.

The chunk contains only comma-separated five-limb unsigned integer initializer rows. It does not define new functions, classes, macros, namespaces, includes, or conditional compilation blocks. It is one contiguous data-only portion of a much larger precomputed constants table used by LLVM libc's long-double Ryu float-to-string conversion path.

## APIs And Exports

- The API surface is the existing header-level `POW10_SPLIT_2` constant array, declared outside this chunk as `constexpr uint64_t POW10_SPLIT_2[][5]`.
- Each visible row has five `uint64_t`-compatible unsigned literals with `u` suffixes. The first four positions commonly hold 64-bit limbs, and the fifth position holds a smaller high limb or packed residual value, still stored in `uint64_t`.
- This chunk contributes rows to the array but does not independently name them. Consumers access these constants by computed array index rather than by a per-row symbol.
- The chunk inherits related table metadata from earlier lines in the same header: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.

## Control Flow

There is no executable control flow in this line range. The only structural flow is compile-time aggregate initialization:

1. Continue the already-open `POW10_SPLIT_2` array initializer from previous chunks.
2. Emit 2535 consecutive five-limb rows.
3. Leave the initializer open for the following chunk at line 53451 and beyond.

Runtime control flow appears in consumers, especially `sources/llvm-project/libc/src/__support/float_to_string.h`. In table mode for negative decimal blocks, that code computes:

- `idx` from the negative binary exponent bucket,
- a table row index `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`,
- a bounds check against `POW10_OFFSET_2[idx + 1]`,
- and then reads `val = POW10_SPLIT_2[p]`.

This chunk may be reached whenever the computed `p` falls within rows 14955-17489.

## State And Data Model

The state in this chunk is precomputed conversion data. It is static, immutable, and available at compile time through a `constexpr` array.

Important data properties visible in the chunk:

- Fixed row width: every row has exactly five unsigned integer entries.
- Fixed limb order: rows are consumed as `UInt<MID_INT_SIZE>`-like multiword values by the float-to-string implementation. The chunk itself does not document endianness, but consumers treat the row as a multi-limb integer object.
- Dense indexing: no row labels or comments exist inside the chunk, so semantic identity is determined only by row position relative to `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- Opaque numeric generation: values appear generated rather than hand-authored. Most rows contain four full-width limbs and one smaller high limb, with occasional small or zero-like high limbs depending on the represented power segment.

Because the row index is implicit, inserting, deleting, or reordering a single line would shift all subsequent constants and corrupt lookups without changing the C++ type.

## Dependencies

This chunk depends on surrounding declarations in `ryu_long_double_constants.h`:

- `#include "hdr/stdint_proxy.h"` for fixed-width integer types.
- `<stddef.h>` for `size_t` used by header constants.
- `TABLE_SHIFT_CONST`, used by table-mode conversion after a row is loaded.
- `POW10_OFFSET_2[130]`, which maps exponent buckets to start offsets in `POW10_SPLIT_2`.
- `MIN_BLOCK_2[130]`, which shifts requested negative decimal block indices into the table's dense row numbering.
- The opening `POW10_SPLIT_2` declaration at line 35960 and the eventual closing brace near the end of the file.

Direct known consumers are in `sources/llvm-project/libc/src/__support/float_to_string.h`, where `POW10_SPLIT_2` is used unless `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` or integer/dyadic calculation modes bypass table lookup. The same consumer also uses `POW10_OFFSET_2` to determine whether all remaining negative blocks are zero in `is_lowest_block`.

## Risks And Fragility

- Positional coupling is the main risk. `POW10_OFFSET_2` stores absolute offsets into `POW10_SPLIT_2`; a row count change anywhere before or inside this chunk invalidates downstream lookups.
- The data is correctness-critical for decimal rendering. A single wrong limb can produce incorrect digits for selected long-double values while leaving most tests unaffected.
- The values are opaque generated constants. There are no local comments, checksums, row labels, or static assertions in this chunk to verify generation provenance or row count.
- Array bounds safety depends on the consumer's `p >= POW10_OFFSET_2[idx + 1]` check and on `idx` being valid for `POW10_OFFSET_2`. This chunk cannot establish those invariants.
- The header uses unsized `POW10_SPLIT_2[][5]`. The compiler verifies row width but not the expected total length against the final offset table entry.
- Manual formatting changes that preserve syntax can still break generated-table review workflows if they alter one-row-per-line structure or introduce non-generated edits.
- Build configuration affects whether this table is used. Table-mode bugs in this chunk may be hidden when libc is built with no-table, integer-calculation, or dyadic-float calculation options.

## Unresolved Cross-Chunk References

- The beginning of `POW10_SPLIT_2` and rows before index 14955 are in earlier chunks. They are needed to validate that the derived row index for line 50916 is continuous.
- Rows after index 17489 continue at line 53451 in the next chunk. The next chunk is needed to verify that the initializer remains syntactically continuous.
- The closing brace of `POW10_SPLIT_2` is far below this chunk, near the end of the file. This chunk alone cannot confirm total array length or final offset consistency with `POW10_OFFSET_2[129]`.
- The exact mathematical generator for these five-limb constants is not present in this slice. Cross-file or upstream-generation research is required to map individual rows to decimal exponent ranges.
- Consumer behavior in `float_to_string.h` is referenced but not fully analyzed here. In particular, `FloatToString` template parameters, `BLOCK_SIZE`, `FRACTION_LEN`, `mul_shift_mod_1e9`, and the representation of `UInt<MID_INT_SIZE>` determine how each row's limbs are interpreted.
