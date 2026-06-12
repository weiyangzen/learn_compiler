# Chunk Research: chunk_7c2fe6db676c_0048

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 118948-120478

## Scope

This chunk is the final slice of `ryu_long_double_constants.h`. It starts in the middle of the generated `constexpr uint64_t POW10_SPLIT_2[][5]` initializer and runs through the end of that table plus the header's closing include-guard directive.

The `POW10_SPLIT_2` declaration begins at line 35960, with row 0 at line 35961. Using that row numbering, this chunk covers rows 82987-84514 inclusive, then the array terminator at line 120476 and `#endif // LLVM_LIBC_SRC___SUPPORT_RYU_LONG_DOUBLE_CONSTANTS_H` at line 120478. The final `POW10_OFFSET_2` entry visible near the top of the file is `84515`, so row 84514 is the last data row in the negative-exponent table.

From the top-level `POW10_OFFSET_2[130]` mapping, the covered rows span:

- the tail of offset bucket 127: rows 82987-83223, with bucket 127 starting at row 81942 and bucket 128 starting at row 83224.
- all of offset bucket 128: rows 83224-84514, ending immediately before sentinel/end offset 84515.

## APIs And Data Surface

This chunk contributes the final entries to:

```c++
constexpr uint64_t POW10_SPLIT_2[][5]
```

Each data line is a five-limb aggregate initializer compatible with `uint64_t[5]` and `UInt<MID_INT_SIZE>`, where this header defines `MID_INT_SIZE = 256 + 64`. Most rows are full five-limb values, while some final rows have leading zero limbs, for example lines 120455-120475. Those sparse rows are still real table entries, not padding.

The chunk also closes the public header surface:

```c++
};

#endif // LLVM_LIBC_SRC___SUPPORT_RYU_LONG_DOUBLE_CONSTANTS_H
```

No functions, classes, namespaces, macros, or type aliases are introduced in this range. The observable API effect is the completion of the `POW10_SPLIT_2` constant array and the syntactic completion of the include-guarded header.

## Control Flow

There is no executable control flow inside this chunk. All behavior is table-driven by consumers outside the file.

The relevant consumer is `sources/llvm-project/libc/src/__support/float_to_string.h`, which includes this header only when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is defined. In table mode for negative exponents, `FloatToString::get_negative_block` computes:

```c++
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
if (p >= POW10_OFFSET_2[idx + 1]) return 0;
val = POW10_SPLIT_2[p];
digits = mul_shift_mod_1e9(mantissa, val, shift_amount);
```

Rows in this chunk are therefore reached indirectly by long-double exponent bucket and requested 9-digit block after the decimal point. `is_lowest_block` uses the same `POW10_OFFSET_2` and `MIN_BLOCK_2` arithmetic to decide whether all later negative blocks are zero, and `zero_blocks_after_point` reads `MIN_BLOCK_2` for the first nonzero block.

## State And Data Effects

The chunk contains immutable compile-time data only. It performs no allocation, I/O, synchronization, mutation, or runtime initialization beyond normal constant emission.

The effective state is positional. Consumers do not name individual rows; they compute a row index `p`. As a result, row order and row count are part of the data contract. The closing brace at line 120476 fixes the inferred size of `POW10_SPLIT_2` at 84515 rows, matching the final offset sentinel.

The values affect decimal digit generation for long-double formatting in the mega-table configuration. A bad limb can silently produce incorrect formatted digits for specific long-double ranges while leaving compilation and most unrelated tests unaffected.

## Dependencies

This chunk depends on declarations and constants outside the line range:

- `uint64_t` from `hdr/stdint_proxy.h`.
- `size_t` from `<stddef.h>`.
- `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, and `MID_INT_SIZE = 256 + 64`.
- `POW10_OFFSET_2[130]`, especially entries 127-129: `81942`, `83224`, and `84515`.
- `MIN_BLOCK_2[130]`, especially entries 127-128: `539` and `544`; entry 129 is a sentinel-style `0`.
- The opening `POW10_SPLIT_2[][5] = {` at line 35960.

Runtime consumers depend on `float_to_string.h`, `UInt<MID_INT_SIZE>`, `internal::mul_shift_mod_1e9`, and the Ryu Printf long-double conversion path.

## Risks And Invariants

The primary invariant is exact numeric fidelity. The rows are generated mathematical constants, and there is no local redundancy that would reveal a swapped digit or wrong limb.

Every row must remain exactly five `uint64_t`-compatible integer literals. Missing or extra limbs would fail compilation; wrong values with the right shape would compile and corrupt conversion output.

The final row count is critical. `POW10_OFFSET_2[129]` is the end sentinel `84515`, so the table must end after row 84514. Adding, deleting, or duplicating a row in this chunk would desynchronize the sentinel and all boundary checks that compare `p >= POW10_OFFSET_2[idx + 1]`.

The chunk begins mid-bucket and ends at the table boundary. The start boundary needs the previous chunk for continuity of bucket 127, while the end boundary must preserve the exact `};` and `#endif` structure. Accidentally moving the terminator or treating zero-heavy rows near the end as filler would break the header.

Large decimal literals use the existing `u` suffix style. Tooling that parses them as 32-bit integers, rewrites suffixes mechanically, or emits signed overflow-prone intermediates could damage the constants.

## Unresolved Cross-Chunk References

The declaration and most rows of `POW10_SPLIT_2` are outside this chunk, so this range is not independently compilable.

The previous chunk owns row 82986 and earlier rows in bucket 127. Continuity with that chunk is required to verify there is no gap or duplicate at line 118948.

The generator or derivation source for these constants is not visible here. Verifying that each five-limb row is the correct scaled power value requires full-table generation logic or upstream reference data.

The formatting entry points and tests that exercise these final rows live outside this header, mainly through `float_to_string.h` and libc printf/long-double conversion tests.

The relationship between this negative-exponent table and the earlier positive table `POW10_SPLIT` is visible only through shared constants and consumers; this chunk only confirms the negative table's final data and closure.
