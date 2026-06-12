# Chunk Research: chunk_a60ec6554864_0038

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 93822-96332

## Scope

This chunk is a contiguous data-only slice of the generated long-double Ryu constants header. It is inside the `constexpr uint64_t POW10_SPLIT_2[][5]` table, which begins at line 35960. The requested range contains 2,511 table rows and no declarations, functions, macros, preprocessor branches, namespace boundaries, comments, or closing braces.

The rows in this range are five-limb `uint64_t` initializer records. Each source line is one record shaped as `{ limb0, limb1, limb2, limb3, limb4 }`, using unsigned integer literals with `u` suffixes. The first visible row is line 93822:

```cpp
{12713544308133482338u, 14826540763707155708u, 15030209233828778494u, 11862140880931262218u, 575477u},
```

The last visible row is line 96332:

```cpp
{13348236617965598406u, 18274126267595814730u, 7456732600948377130u, 17726416003712489476u, 3599441u},
```

## APIs And Data Defined

- This chunk contributes entries to `POW10_SPLIT_2`, a header-level `constexpr uint64_t` lookup table with five 64-bit limbs per entry.
- It does not define a new API by itself; its API surface is positional. Consumers index `POW10_SPLIT_2[p]`, so each row's meaning is determined by its absolute table index and by `POW10_OFFSET_2`/`MIN_BLOCK_2`.
- Within `POW10_SPLIT_2`, this line range covers zero-based table indices `57861..60371` inclusive.
- The range starts in the group whose offset metadata is `POW10_OFFSET_2[106] = 57328` and `MIN_BLOCK_2[106] = 450`; for that group, this chunk covers `p = 57861..58399`, corresponding to decimal block indices `983..1521`.
- It fully covers group `107`, where `POW10_OFFSET_2[107] = 58400` and `MIN_BLOCK_2[107] = 454`; for that group, this chunk covers `p = 58400..59481`, corresponding to decimal block indices `454..1535`.
- It partially covers group `108`, where `POW10_OFFSET_2[108] = 59482` and `MIN_BLOCK_2[108] = 458`; for that group, this chunk covers `p = 59482..60371`, corresponding to decimal block indices `458..1347`.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time constant data.

The relevant consuming flow is in `sources/llvm-project/libc/src/__support/float_to_string.h` table mode:

1. Conversion code derives `idx` from a negative binary exponent using `IDX_SIZE`.
2. It returns zero for blocks before `MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It returns zero if `p >= POW10_OFFSET_2[idx + 1]`.
5. Otherwise it loads `val = POW10_SPLIT_2[p]` and uses that multi-limb value in later multiply/shift decimal-block extraction.

This chunk affects that flow only when the computed `p` lands in `57861..60371`.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants become part of the program image for long-double float-to-decimal conversion when the mega long double table is used.
- The table rows represent precomputed multi-limb chunks used to avoid recalculating large powers during conversion.
- Because the array type is `uint64_t[][5]`, every row must remain exactly five elements wide. A row with too few or too many limbs would either fail compilation or corrupt positional interpretation depending on the edit.
- Numeric values are expected to fit within `uint64_t`. The fifth limb is often much smaller than 64 bits in this range, but it is still stored as a `uint64_t` element.

## Dependencies

- The table declaration and constants above this chunk come from the same header:
  - `TABLE_SHIFT_CONST = 120`
  - `IDX_SIZE = 128`
  - `MID_INT_SIZE = 256 + 64`
  - `POW10_OFFSET_2[130]`
  - `MIN_BLOCK_2[130]`
- `float_to_string.h` is the visible consumer of `POW10_SPLIT_2`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, `IDX_SIZE`, and `TABLE_SHIFT_CONST`.
- The active code path depends on build-time configuration. In table mode, `POW10_SPLIT_2[p]` is read directly. Other configurations can use calculation helpers instead of this table.
- The correctness of this chunk depends on the generator or source data that produced the full Ryu long-double table; that generator is not visible in this chunk.

## Risks And Invariants

- The primary invariant is positional integrity. Reordering, deleting, inserting, or changing one row shifts or corrupts every later `p` lookup.
- Chunk boundaries split logical metadata groups. This range starts after group 106 began and ends before group 108 finishes, so this chunk is not independently meaningful without earlier and later rows.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` must stay synchronized with table length and row ordering. A numeric table edit can compile while producing incorrect decimal output.
- Values are dense generated constants with no local semantic labels. Manual review cannot infer a row's correctness from neighboring rows except for shape and range checks.
- The fifth limb's smaller-looking values are not padding. Treating them as comments, flags, or optional data would break the five-limb integer representation.
- Since this is in a widely included header, edits can increase compile time, object size, or binary data size if the table is duplicated by linkage or configuration choices.

## Unresolved Cross-Chunk References

- Lines before 93822 contain the declaration of `POW10_SPLIT_2` and all table rows for indices `0..57860`.
- Lines after 96332 contain the rest of group 108, subsequent groups through `POW10_OFFSET_2[129]`, and the closing `};`/include guard.
- The exact mathematical generation formula for each five-limb row is outside this chunk.
- The full long-double conversion behavior is determined by `float_to_string.h`, floating-point format traits, and build flags such as table-vs-calculation mode, none of which are defined in this chunk.
