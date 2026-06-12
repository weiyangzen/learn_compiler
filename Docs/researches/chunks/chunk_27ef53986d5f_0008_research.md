# Chunk Research: chunk_27ef53986d5f_0008

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 17814-20327

## Scope

This chunk is a middle segment of the generated `constexpr uint64_t POW10_SPLIT[][5]` initializer. It contains 2,514 consecutive rows, each with five unsigned integer limbs. There are no declarations, functions, preprocessor branches, namespaces, comments, or closing braces inside the requested range; every line is one array element.

The enclosing header defines constants for LLVM libc's Ryu-based floating-point-to-string support when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` selects the long-double table. The relevant surrounding declarations are:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET[]`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT[][5]`, which begins at line 59 and continues past this chunk to line 35958
- `POW10_SPLIT_2[][5]`, which begins after `POW10_SPLIT` at line 35960

## APIs and Data Contract

The chunk contributes only to the exported header-level constant object `POW10_SPLIT`. Because the array is declared as `constexpr uint64_t POW10_SPLIT[][5]`, each row in this chunk is a compile-time `UInt<MID_INT_SIZE>`-compatible value split into five 64-bit words.

The visible row shape is consistent across the chunk:

- The first four fields commonly span full `uint64_t` values.
- The fifth field is a smaller unsigned limb or metadata-like high word, still stored as `uint64_t`.
- All literals carry the `u` suffix, so the initializer relies on standard unsigned integer conversion into `uint64_t` elements.

No row labels or local indexes are present. Consumers must address these rows through the enclosing table's offset arrays, not through names defined in this chunk.

## Control Flow

There is no local control flow in this range. The control flow is entirely in consumers, especially `sources/llvm-project/libc/src/__support/float_to_string.h`.

The table-backed positive block path does the relevant lookup as:

```cpp
val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];
```

That lookup occurs in `FloatToString<T>::get_positive_block` when table mode is active. The index `idx` is derived from the binary exponent using `IDX_SIZE`, and `block_index` identifies a 9-digit decimal block. After lookup, the selected five-limb value is multiplied against the mantissa through `internal::mul_shift_mod_1e9`, with a shift based on `TABLE_SHIFT_CONST`, the coarse positive exponent, and the actual exponent.

Negative-exponent table mode uses `MIN_BLOCK_2`, `POW10_OFFSET_2`, and `POW10_SPLIT_2`, not rows from this chunk.

## State

This chunk has no mutable state. Its data is compile-time immutable and shared through the header. State affected by these rows lives in consuming conversion objects:

- `FloatToString<T>` stores `exponent` and `mantissa`.
- Positive block requests compute an index into `POW10_SPLIT`.
- The returned row becomes a temporary `UInt<MID_INT_SIZE> val`.
- `val` is consumed immediately to compute one decimal digit block.

The correctness state invariant is table alignment: rows in this chunk must remain in exact generated order relative to all rows before and after it, because `POW10_OFFSET` encodes positions into the single contiguous `POW10_SPLIT` array.

## Dependencies

Direct dependencies visible from the enclosing file:

- `hdr/stdint_proxy.h` provides fixed-width integer types such as `uint32_t`, `uint16_t`, and `uint64_t`.
- `<stddef.h>` provides `size_t`.
- The constants are intended to be included by `float_to_string.h` under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.

Consumer-side dependencies visible from `float_to_string.h`:

- `UInt<MID_INT_SIZE>` must be constructible from a five-limb initializer row.
- `internal::mul_shift_mod_1e9` consumes the selected row as a multiprecision value.
- `POW10_OFFSET` and `IDX_SIZE` determine which contiguous subsection of `POW10_SPLIT` is valid for a given exponent.
- `TABLE_SHIFT_CONST` must match the precomputed table generation parameters.

## Risks

- Off-by-one or accidental row deletion in this chunk would silently corrupt all later `POW10_SPLIT` indexing because the array has no per-row identifiers.
- Manual edits are high risk: the table appears generated, and a single wrong limb would produce incorrect decimal conversion for specific long-double exponent/block combinations.
- The unsized first dimension of `POW10_SPLIT` means the compiler accepts the available row count; semantic validity depends on `POW10_OFFSET` values staying synchronized with the generated rows.
- Because this chunk is only a middle segment, it cannot be validated independently for complete table size, final braces, or offset coverage.
- Large constexpr table size affects compile time and binary size when the mega long-double table macro is enabled.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT` and the first rows are outside this chunk at lines 59 and following.
- The end of `POW10_SPLIT` is outside this chunk at line 35958, so this chunk cannot confirm the full row count or closing syntax by itself.
- `POW10_OFFSET[]` values before line 59 map exponents to row ranges that may enter this chunk, but the chunk does not reveal which decimal exponent groups correspond to its rows.
- Rows immediately before line 17814 and after line 20327 are required to preserve contiguous indexing.
- `POW10_SPLIT_2` and negative-block handling are separate cross-chunk data and are not defined here.
