# Chunk Research: chunk_8b3964fa6357_0027

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 66102-68623

## Chunk Role

This chunk is a contiguous middle slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer declared earlier in `ryu_long_double_constants.h` at line 35960. It contains data rows only: each line initializes one five-limb unsigned integer entry used by LLVM libc's long-double Ryu/float-to-string table mode for negative binary exponents.

The first line in this chunk corresponds to `POW10_SPLIT_2[30141]`, computed from the table start at line 35961. The last line corresponds to `POW10_SPLIT_2[32662]`. The row shape is uniform:

- four 64-bit limbs in decimal `uint64_t` literal form
- one smaller high limb in the fifth slot, still stored as `uint64_t`
- a trailing comma, because the surrounding table continues after this chunk

## APIs and Data Exposed

This chunk does not declare functions, classes, macros, or standalone symbols. Its visible API contribution is the continuation of the header-level `POW10_SPLIT_2` constant table.

The table is consumed indirectly through inclusion of this constants header by `sources/llvm-project/libc/src/__support/float_to_string.h`. In table mode, `FloatToString::get_negative_block` derives an index `p` and performs:

```cpp
val = POW10_SPLIT_2[p];
```

The related metadata arrays that make entries in this chunk addressable are declared before the table:

- `IDX_SIZE = 128`, so each metadata index covers a group of 128 binary exponents.
- `TABLE_SHIFT_CONST = 120`, used with the selected table entry when shifting/multiplying.
- `MID_INT_SIZE = 320`, matching the five 64-bit limbs in each table row.
- `POW10_OFFSET_2[130]`, giving the start offset in `POW10_SPLIT_2` for each negative-exponent group.
- `MIN_BLOCK_2[130]`, giving the first nonzero decimal block for each negative-exponent group.

The chunk's row interval crosses these `POW10_OFFSET_2` bands:

- rows 30141-30542: tail of metadata index 80, where `POW10_OFFSET_2[80] = 29768` and `POW10_OFFSET_2[81] = 30543`
- rows 30543-31327: all of metadata index 81
- rows 31328-32121: all of metadata index 82
- rows 32122-32662: beginning of metadata index 83, which continues beyond this chunk to `POW10_OFFSET_2[84] = 32926`

## Control Flow

There is no executable control flow inside lines 66102-68623. Runtime control flow enters this data through `float_to_string.h` when formatting a negative-exponent long double and table mode is enabled.

The relevant consumer flow is:

1. `get_negative_block(block_index)` runs only when `exponent < 0`.
2. It computes `idx = -exponent / IDX_SIZE`.
3. It returns zero early when `block_index < MIN_BLOCK_2[idx]`.
4. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It returns zero early when `p >= POW10_OFFSET_2[idx + 1]`.
6. Otherwise it loads `POW10_SPLIT_2[p]` and passes that multi-limb value to `internal::mul_shift_mod_1e9`.

`is_lowest_block` and `zero_blocks_after_point` also depend on the same `POW10_OFFSET_2` and `MIN_BLOCK_2` metadata, so the row ranges represented in this chunk are part of both digit extraction and termination/zero-block decisions.

## State and Invariants

The chunk is immutable compile-time state. It has no mutable variables and no side effects.

Important invariants visible from this chunk and its surrounding declarations:

- Every initializer must have exactly five elements to match `POW10_SPLIT_2[][5]`.
- All literals are unsigned decimal constants with a `u` suffix and must fit in `uint64_t`.
- Entry order is semantic. The table is indexed by computed offsets, not by named keys.
- The table must remain consistent with `POW10_OFFSET_2` and `MIN_BLOCK_2`; an inserted, deleted, or reordered row would shift every following computed lookup.
- Because `MID_INT_SIZE` is 320 bits, consumers expect each row to represent a five-limb integer suitable for `UInt<320>` construction/assignment.

## Dependencies

Direct dependencies for the declarations around this chunk are:

- `hdr/stdint_proxy.h` for fixed-width integer typedefs such as `uint64_t`, `uint32_t`, and `uint16_t`
- `<stddef.h>` for `size_t`

Downstream dependencies and consumers include:

- `sources/llvm-project/libc/src/__support/float_to_string.h`, which uses `POW10_SPLIT_2`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, `IDX_SIZE`, `TABLE_SHIFT_CONST`, and `MID_INT_SIZE`
- LLVM libc integer helpers such as `UInt<MID_INT_SIZE>` and `internal::mul_shift_mod_1e9`
- compile-time configuration macros in the consumer path; this table is used only outside `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, and `LIBC_COPT_FLOAT_TO_STR_NO_TABLE` alternatives

## Risks

The main risk is data integrity rather than local logic. A single incorrect limb can cause wrong decimal digits for a narrow set of long-double values with negative exponents. Because the entries are dense generated constants, manual review cannot easily validate numerical correctness by inspection.

Other risks:

- Off-by-one alignment errors between this table and `POW10_OFFSET_2` would silently load the wrong 320-bit constant.
- The chunk starts and ends mid-band/mid-table, so validation requires adjacent chunks to confirm no row is missing or duplicated at boundaries.
- The fifth limb often contains values well below 64 bits but is still part of the 320-bit representation; treating it as metadata instead of a limb would be incorrect.
- Header size and compile-time memory pressure are substantial because this is a very large `constexpr` array.
- The data path is compile-configuration sensitive; alternate calculation modes may bypass this table, hiding defects unless table-mode tests are run.

## Unresolved Cross-Chunk References

This chunk relies on declarations outside the requested line range:

- the opening declaration of `POW10_SPLIT_2[][5]` at line 35960
- `POW10_OFFSET_2`, `MIN_BLOCK_2`, `IDX_SIZE`, `TABLE_SHIFT_CONST`, and `MID_INT_SIZE` near the top of the file
- the preceding rows before `POW10_SPLIT_2[30141]`, especially rows in metadata index 80
- the following rows after `POW10_SPLIT_2[32662]`, because metadata index 83 continues through row 32925
- the final closure of the `POW10_SPLIT_2` initializer and include guard later in the file
- consumer semantics in `float_to_string.h`, especially negative-block indexing and lowest-block detection

