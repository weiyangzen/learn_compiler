# Chunk Research: chunk_bd5a95610fd1_0013

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 30376-32885

## Scope

This chunk is a contiguous middle section of the generated `constexpr uint64_t POW10_SPLIT[][5]` table declared near line 59. The requested range contains 2,510 initializer rows, corresponding to `POW10_SPLIT` row indices 30316 through 32825 if line 60 is row index 0.

The chunk starts with:

```cpp
{2622213222546860490u, 9807461640160352925u, 14940397843543415397u, 9503410052548034891u, 1021472u},
```

and ends with:

```cpp
{13507375278176215728u, 2850418079477977913u, 6889988543919083399u, 12234065503489028477u, 1333042u},
```

The next row at line 32886 continues the same initializer, so this chunk does not close any declaration.

## APIs And Data Shape

No functions, classes, macros, or new symbols are declared in this slice. Its API surface is its contribution to the existing `POW10_SPLIT` object:

```cpp
constexpr uint64_t POW10_SPLIT[][5]
```

Each row has exactly five unsigned integer literals. The consumer treats each row as a fixed-width multi-limb integer table entry for long-double decimal conversion. The surrounding file also defines related indexing constants and tables:

```cpp
constexpr size_t TABLE_SHIFT_CONST = 120;
constexpr size_t IDX_SIZE = 128;
constexpr size_t MID_INT_SIZE = (256 + 64);
constexpr uint32_t POW10_OFFSET[];
```

Those declarations are outside this chunk but are required to interpret these rows.

## Control Flow

There is no local control flow in this chunk. The relevant control flow is external, in `sources/llvm-project/libc/src/__support/float_to_string.h`, where table mode for positive powers uses:

```cpp
val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];
```

The selected row is then passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)`. Therefore every row in this chunk can affect a particular positive-exponent/block-index decimal digit window when table mode is active.

The lookup path is guarded by compile-time configuration. If `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT` or `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC` is selected, the consumer computes equivalent values instead of reading `POW10_SPLIT`. In default table mode, these rows are directly used.

## State

The only state in this range is immutable compile-time data. There are no mutable globals, static locals, side effects, or initialization-order concerns.

The data is position-sensitive. Its semantic meaning comes from row order, `POW10_OFFSET`, and `block_index`; individual rows have no labels. This chunk includes several sparse/tail entries with zero high limbs and marker-like rows of the form `{1u, 0u, 0u, 0u, ...u}` at lines 30628, 31142, 31660, 32182, and 32709. These appear to be section boundaries within the generated table and must remain in sequence with adjacent rows.

## Dependencies

Direct dependencies visible from the file:

- `hdr/stdint_proxy.h` for fixed-width integer types such as `uint64_t` and `uint32_t`.
- `<stddef.h>` for `size_t`.
- The surrounding `POW10_OFFSET` table for locating a coarse exponent section within `POW10_SPLIT`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE`, which must stay compatible with the generated values.

Runtime/consumer dependencies visible outside this chunk:

- `float_to_string.h` includes `ryu_long_double_constants.h`.
- `FloatToString` table mode indexes `POW10_SPLIT` for positive blocks.
- `UInt<MID_INT_SIZE>` must be able to receive the five-limb initializer row.
- `internal::mul_shift_mod_1e9` depends on the row representing the correct shifted power data.

## Risks

- Any row insertion, deletion, or reordering in this chunk would desynchronize `POW10_OFFSET` from `POW10_SPLIT`, causing incorrect decimal digits for affected long-double conversions.
- A single changed literal can produce subtle conversion errors only for the exponent/block combinations that map to that row.
- Because the array bound is inferred, compile-time shape checking only verifies five values per row, not total row count or offset consistency.
- The table is generated-looking and very large, so manual edits are high risk unless backed by the generator or independent verification tests.
- The high-limb zero rows near internal section tails are easy to mistake for padding, but they are part of the indexed data stream.

## Unresolved Cross-Chunk References

- The start of the `POW10_SPLIT` declaration and the first 30,316 rows are in earlier chunks.
- The row immediately before this chunk, line 30375, is needed to verify continuity at the lower boundary.
- The row immediately after this chunk, line 32886, is needed to verify continuity at the upper boundary.
- The close of `POW10_SPLIT` appears later, before `POW10_SPLIT_2` begins at line 35960.
- The generation source for these constants is not visible in this chunk, so the mathematical derivation of each literal remains external.
- The exact exponent ranges covered by row indices 30316-32825 require resolving `POW10_OFFSET` values against `block_index` ranges from adjacent table chunks.
