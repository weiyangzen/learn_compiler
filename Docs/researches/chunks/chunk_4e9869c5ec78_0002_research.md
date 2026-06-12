# Chunk Research: chunk_4e9869c5ec78_0002

Source path: `sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed_full_table.h`  
Line range: 3526-4419

## Scope And Purpose

This chunk is the final portion of the generated Ryu `d2fixed` full power-of-10 lookup table. It consists almost entirely of initializer rows for `POW10_SPLIT_2`, followed by the closing `};` for that array and the closing `#endif // RYU_D2FIXED_FULL_TABLE_H` include guard.

The visible rows are `uint64_t[3]` triples. Because `POW10_SPLIT_2` begins at line 1283 and its first element is on line 1284, this line range covers table indices 2242 through 3132, then the array terminator. The table has 3133 rows total, so this chunk contains the tail of the array.

## APIs And Entry Points

No functions, classes, macros, or callable APIs are declared in this line range. The chunk contributes data to the earlier declaration:

- `static const uint64_t POW10_SPLIT_2[3133][3]`

The public surface of this chunk is therefore the availability and correctness of the final `POW10_SPLIT_2` entries and the proper closure of the header guard. Consumers do not name these rows directly; they compute indices through:

- `POW10_OFFSET_2[idx]`
- `MIN_BLOCK_2[idx]`
- `POW10_OFFSET_2[idx] + i - MIN_BLOCK_2[idx]`

The visible consumer in `sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed.c` passes selected rows to `mulShift_mod1e9(m2 << 8, POW10_SPLIT_2[p], j + 8)` while printing fixed or exponential decimal forms for binary doubles with negative binary exponents.

## Control Flow

There is no executable control flow inside this chunk. Its effect is compile-time initialization of static constant data.

Runtime control flow involving this data occurs in `d2fixed.c`:

- For fixed-format output with `e2 < 0`, the code computes `idx = -e2 / 16`, skips known leading zero blocks using `MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + i - MIN_BLOCK_2[idx]`, and reads `POW10_SPLIT_2[p]` if `p < POW10_OFFSET_2[idx + 1]`.
- For exponential-format output, similar logic starts at `MIN_BLOCK_2[idx]` and reads `POW10_SPLIT_2[p]` until enough decimal digits are available or the next offset sentinel is reached.
- If `p` reaches `POW10_OFFSET_2[idx + 1]`, the consumer treats remaining blocks as zero rather than reading past the current table segment.

Within the offset layout, this chunk starts in the segment beginning at `POW10_OFFSET_2[57] == 2235` and extends through the final real segment ending just before the sentinel `POW10_OFFSET_2[68] == 3133`. It therefore includes the tail of one segment plus the remaining high-`idx` segments used for very negative double exponents.

## State And Data Flow

The state in this chunk is immutable static table data:

- Each row has three unsigned 64-bit limbs.
- Rows are ordered contiguously and are addressed only by numeric index.
- Many late rows have a zero low limb or two zero leading limbs, especially near segment boundaries where the precomputed decimal-block multiplier has sparse low/high parts.
- Lines 4408-4416 include the final entries, ending with two rows where the first two limbs are zero.
- Line 4417 closes `POW10_SPLIT_2`; line 4419 closes the include guard.

The data flow is precision-sensitive. `mulShift_mod1e9` treats each row as a multi-limb multiplier, multiplies it by the scaled double mantissa, right-shifts by a table-dependent amount, and extracts a base-1e9 block. A single changed limb, missing row, reordered row, or wrong array length changes decimal output for some fixed/exponential conversions.

## Dependencies

This chunk depends on declarations earlier in the same header:

- `#define TABLE_SIZE_2 69`
- `#define ADDITIONAL_BITS_2 120`
- `POW10_OFFSET_2[TABLE_SIZE_2]`
- `MIN_BLOCK_2[TABLE_SIZE_2]`
- The opening declaration of `POW10_SPLIT_2[3133][3]`

It also depends on translation-unit context for integer typedefs: the header uses `uint16_t`, `uint8_t`, and `uint64_t`, so includers must already have the relevant fixed-width integer types available.

Visible external consumers are in `sources/gcc/libstdc++-v3/src/c++17/ryu/d2fixed.c`, where `POW10_SPLIT_2` is used by `mulShift_mod1e9` during decimal block generation. The exact arithmetic also depends on the Ryu integer-multiplication path selected by configuration macros such as `HAS_UINT128` or `HAS_64_BIT_INTRINSICS`.

## Risks And Edge Cases

- This is generated numeric data, not self-describing code. Reviewers cannot easily validate individual constants by inspection; correctness depends on the generator and table/index invariants.
- The requested range starts in the middle of a `POW10_SPLIT_2` offset segment. Any per-segment reasoning must combine this chunk with preceding rows for the same `idx`.
- The final rows are adjacent to the array terminator. Off-by-one mistakes around `POW10_OFFSET_2[68] == 3133`, the declared row count, or the closing brace would produce either compile errors or out-of-bounds reads in consumers.
- Consumers rely on `p >= POW10_OFFSET_2[idx + 1]` checks before reading. That makes the sentinel offset essential for the highest valid `idx`.
- Since these constants feed decimal formatting, corruption may surface only as rare conversion mismatches for particular small-magnitude doubles or large requested precisions.
- The `u` suffix is used on constants stored into `uint64_t`. The literals exceed 32 bits in many rows; C/C++ literal typing rules must still select a type wide enough. This is standard for these unsuffixed-width decimal literals with `u`, but table regeneration should preserve compiler portability.

## Unresolved Cross-Chunk References

- The declaration and first 2242 rows of `POW10_SPLIT_2` are before line 3526.
- The `POW10_OFFSET_2` and `MIN_BLOCK_2` arrays that define segment boundaries and leading-zero block skips are before this chunk.
- The generation algorithm or source script for these table constants is not visible in this header chunk.
- The arithmetic meaning of each triple is implemented in `mulShift_mod1e9` and related multiplication helpers in `d2fixed.c`, outside this source path.
- The include context that supplies fixed-width integer typedefs is outside this header.
