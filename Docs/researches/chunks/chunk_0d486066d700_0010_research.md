# Chunk Research: chunk_0d486066d700_0010

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 22841-25356

## Scope

This chunk is a data-only slice of the `constexpr uint64_t POW10_SPLIT[][5]` initializer declared near the top of `ryu_long_double_constants.h`. The chunk starts and ends in the middle of that table: line 22841 is a table row, and line 25356 is also a table row followed immediately by more rows in the next chunk.

The chunk contains 2,516 consecutive initializer rows. Each row has five unsigned integer limbs:

```c++
{uint64_limb_0, uint64_limb_1, uint64_limb_2, uint64_limb_3, uint64_limb_4}
```

Most values are full-width decimal `uint64_t` constants with a `u` suffix. Some rows are sparse and use zero limbs, for example rows 22988-22990, 23433-23435, 23883-23885, 24337-24339, 24795-24797, and 25257-25259. Those sparse rows appear to mark transitions within the generated table data, but the exact group boundaries require the offset arrays and neighboring rows outside this chunk.

## APIs And Data Surface

This chunk contributes entries to the header-level API/data symbol:

- `constexpr uint64_t POW10_SPLIT[][5]`

The surrounding header also defines the indexing and arithmetic constants used with this table:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET[]`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT_2[][5]`

This chunk does not introduce functions, types, macros, namespaces, or control statements. Its observable API effect is compile-time availability of these specific rows as part of `POW10_SPLIT`.

## Control Flow

There is no local control flow in lines 22841-25356. Control flow is external and table-driven.

The visible consumer path is in `sources/llvm-project/libc/src/__support/float_to_string.h`. In table mode, positive-block conversion computes:

```c++
idx = ceil(exponent / IDX_SIZE) for non-negative exponents, otherwise 0;
pos_exp = idx * IDX_SIZE;
val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];
shift_amount = TABLE_SHIFT_CONST + pos_exp - exponent;
digits = mul_shift_mod_1e9(mantissa, val, shift_amount);
```

This means rows in this chunk are selected indirectly by `POW10_OFFSET[idx] + block_index`, not by symbolic names. The same `float_to_string.h` code uses `POW10_SPLIT_2`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` for negative exponent paths, but this chunk belongs to the positive split table.

## State

The state is immutable compile-time data. There are no mutable globals or runtime side effects in this chunk.

Each row represents a five-limb `UInt<MID_INT_SIZE>`-compatible value. With `MID_INT_SIZE` set to 320 bits, the five `uint64_t` limbs match the storage width expected by the long-double table-mode conversion path.

The chunk's correctness depends on preserving:

- row order;
- exact decimal limb values;
- row count and continuity with previous and next chunks;
- the five-limb shape for every initializer;
- sparse zero-limb rows where present.

## Dependencies

Direct declarations required by this chunk are outside the chunk:

- `uint64_t` comes from `hdr/stdint_proxy.h`.
- `size_t` comes from `<stddef.h>`.
- The enclosing declaration `constexpr uint64_t POW10_SPLIT[][5] = {` begins at line 59.
- The table closes much later, before `POW10_SPLIT_2` begins at line 35960.

Runtime/compile-time consumers visible outside this file include:

- `float_to_string.h`, which uses `POW10_SPLIT`, `POW10_OFFSET`, `IDX_SIZE`, `TABLE_SHIFT_CONST`, and `MID_INT_SIZE`.
- `internal::mul_shift_mod_1e9`, which receives the selected five-limb value.
- `UInt<MID_INT_SIZE>`, which stores the selected row for arithmetic.

## Risks

The main risk is silent numeric corruption. Because the rows are generated constants with no local semantic labels, changing a single digit, moving a row, inserting a row, or deleting a row can produce wrong decimal conversion results while still compiling.

Indexing risk is high because consumers address rows through `POW10_OFFSET[idx] + block_index`. Any mismatch between this chunk's physical row positions and `POW10_OFFSET[]` will select the wrong precomputed power data.

Boundary risk is present because this chunk starts and ends mid-initializer table. A merge, formatting operation, or chunk-local edit can accidentally duplicate or omit the boundary rows around lines 22840/22841 and 25356/25357.

Type risk is low if values remain as integer literals accepted for `uint64_t`, but the suffix style is inconsistent with strict fixed-width spelling: literals use `u`, not `ULL`. The existing file relies on the compiler selecting an unsigned integer type wide enough for large decimal constants. Any tooling that rewrites suffixes or parses these values with narrower assumptions could break the table.

Sparse rows with several zero limbs are especially risky. They look visually simple but are part of the generated numeric sequence and must not be treated as padding or removable placeholders.

## Unresolved Cross-Chunk References

The exact semantic meaning of each row in this chunk is unresolved without the generator or the complete mapping from `POW10_OFFSET[]` entries to table row ranges.

The previous chunk owns the immediate predecessor row at line 22840 and earlier entries in the same `POW10_SPLIT` table. Continuity with that chunk is required to verify that line 22841 is the next intended row.

The next chunk owns line 25357 and following rows. Continuity with that chunk is required to verify that line 25356 is not the end of a logical group.

The closing size of `POW10_SPLIT` is implicit because the declaration uses `[][5]`. The total row count and the validity of all `POW10_OFFSET[]` lookups can only be verified at full-file or merged-report scope.

The relationship between this positive table and the later `POW10_SPLIT_2` negative table is visible only through shared constants and consumers in `float_to_string.h`; this chunk does not expose how the two generated datasets were derived or validated.
