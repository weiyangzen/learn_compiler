# Chunk Research: chunk_bac5a76df13b_0033

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 81240-83750

## Scope

This chunk is a contiguous middle segment of the generated `constexpr uint64_t POW10_SPLIT_2[][5]` initializer. The table begins at line 35960, so this slice corresponds to table entries roughly `POW10_SPLIT_2[45279]` through `POW10_SPLIT_2[47789]`, inclusive. Each line in the chunk is one five-limb unsigned integer record:

```c++
{limb0, limb1, limb2, limb3, limb4},
```

The chunk contains data only. It does not define functions, classes, macros, or local control-flow constructs.

## APIs And Data Contract

The visible API contribution is part of:

```c++
constexpr uint64_t POW10_SPLIT_2[][5]
```

The consumer treats each row as a fixed-size multiword value used by long-double Ryu formatting in table mode. The surrounding header also defines related indexing metadata:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`

The main consumer visible from this repository is `sources/llvm-project/libc/src/__support/float_to_string.h`, where negative decimal blocks use:

```c++
const uint32_t p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

and lowest-block detection compares the same computed `p` against `POW10_OFFSET_2[idx + 1]`.

Based on `POW10_OFFSET_2`, this chunk spans the table regions associated with offset ranges:

- `idx = 94`: entries starting at offset `45230`; this chunk begins within that region at approximately offset `45279`.
- `idx = 95`: entries `46184` through `47147`.
- `idx = 96`: entries starting at `47148`; this chunk ends before the next boundary at `48121`.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is external:

1. `float_to_string.h` computes an exponent-derived `idx`.
2. It rejects blocks before `MIN_BLOCK_2[idx]`.
3. It computes a flat table position `p`.
4. It returns zero if `p >= POW10_OFFSET_2[idx + 1]`.
5. Otherwise it loads `POW10_SPLIT_2[p]` and passes the five-limb value into `mul_shift_mod_1e9`.

This chunk only supplies possible `val` rows for step 5.

## State

The chunk is immutable compile-time state. There are no mutable globals or side effects. Important state invariants visible in the rows:

- Every row has exactly five `uint64_t`-typed unsigned literals.
- The first four limbs may occupy the full `uint64_t` range.
- The fifth limb is much smaller in this chunk, generally a bounded high word used as part of the generated split representation.
- Rows are position-sensitive; their meaning depends entirely on their flat index in `POW10_SPLIT_2`.

Because the array has no explicit first dimension, the compiler infers total row count from all chunks of the initializer. Insertions, deletions, reordering, or malformed row arity in this chunk would shift every later table index and break consumers.

## Dependencies

Local dependencies visible from the header:

- `hdr/stdint_proxy.h` provides fixed-width integer aliases such as `uint64_t` and `uint32_t`.
- `<stddef.h>` provides `size_t`.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` define how callers map exponent/block state into this table.

External generation dependency is implied by the file shape: this is generated numeric data for long-double Ryu conversion. The exact mathematical derivation is not visible in this chunk and must be recovered from the generator or adjacent documentation if validation is needed.

## Risks

- Index coupling risk: this slice sits in the middle of `POW10_SPLIT_2`; any row count change silently invalidates all later flat offsets.
- Numeric integrity risk: each literal is opaque generated data. A one-digit typo still compiles but can produce incorrect long-double decimal conversion for a narrow exponent/block range.
- Boundary risk: the chunk starts and ends inside offset regions, not at `POW10_OFFSET_2` group boundaries. Cross-chunk validation is required to confirm complete `idx = 94` and `idx = 96` regions.
- Type risk: literals rely on the `u` suffix and `uint64_t` destination. Values above 32 bits are common; changing the element type or suffix style would be unsafe.
- Testability risk: failures may only appear for specific long-double exponents and negative block indices that map to offsets `45279-47789`.

## Unresolved Cross-Chunk References

- The declaration start and earlier rows of `POW10_SPLIT_2` are outside this chunk, including the exact beginning of the `idx = 94` region at offset `45230`.
- The continuation after line 83750 is outside this chunk, including the rest of the `idx = 96` region through offset `48120`.
- The full `POW10_OFFSET_2`/`MIN_BLOCK_2` validation, total inferred row count, and final closing brace of the array must be checked by neighboring or merged reports.
- The generator or provenance for these constants is not visible in this slice, so this chunk cannot independently prove the mathematical correctness of the five-limb records.
