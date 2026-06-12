# Chunk Research: chunk_59d7a31fc249_0045

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 111413-113924

## Scope

This chunk is a contiguous data-only slice inside the generated `constexpr uint64_t POW10_SPLIT_2[][5]` table. The table starts at line 35960, so this line range corresponds to `POW10_SPLIT_2[75452]` through `POW10_SPLIT_2[77963]`.

Every line in the requested range is a five-limb unsigned integer initializer:

```cpp
{ limb0u, limb1u, limb2u, limb3u, limb4u },
```

There are no local declarations, functions, macros, comments, namespace boundaries, or table delimiters in this chunk. The chunk is therefore meaningful only as ordered table payload for the enclosing generated header.

## APIs And Data Provided

The chunk contributes precomputed long-double Ryu constants to `POW10_SPLIT_2`, the negative-exponent mega-table used when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` selects this header from `float_to_string.h`.

The relevant header-level constants are declared outside this range:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT_2[][5]`

The visible entries are five `uint64_t` limbs per row, matching the 320-bit `MID_INT_SIZE` shape. Using the surrounding offset metadata, this chunk covers:

- `idx = 121`, partial bucket: entries `75452-75683`, block indices `1504-1735`, `pos_exp = 15488`
- `idx = 122`, full bucket: entries `75684-76915`, block indices `518-1749`, `pos_exp = 15616`
- `idx = 123`, partial bucket: entries `76916-77963`, block indices `522-1569`, `pos_exp = 15744`

## Control Flow

There is no executable control flow in this chunk. Its values are reached by table-mode negative-exponent conversion in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The consumer computes an exponent bucket and table position:

```cpp
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

The caller returns zero before the table load when `block_index < MIN_BLOCK_2[idx]` or when `p >= POW10_OFFSET_2[idx + 1]`. For positions in this chunk, the loaded `UInt<MID_INT_SIZE>` value is passed to `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` to extract a 9-digit decimal block for a negative binary exponent.

Related helper paths use the same `POW10_OFFSET_2` and `MIN_BLOCK_2` metadata to determine whether a requested negative block is the lowest nonzero block and how many zero blocks follow the decimal point.

## State And Invariants

The chunk is immutable `constexpr` state. Correctness depends on these invariants:

- Row order is semantic; consumers address rows by numeric index, not by names.
- Each row must keep exactly five unsigned limbs so it remains compatible with `MID_INT_SIZE = 320`.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` must remain synchronized with the omitted leading zero blocks and row counts for each negative-exponent bucket.
- The rows before line 111413 and after line 113924 must remain contiguous with this chunk. Any insertion, deletion, or reordering would shift later indices.
- The high limb is often much smaller than 64 bits, but it is still part of the fixed five-limb representation and must not be normalized away.

No local monotonic pattern or checksum is visible in the values, so the table cannot be audited reliably from this chunk alone.

## Dependencies

Direct enclosing-header dependencies:

- `hdr/stdint_proxy.h` for `uint32_t`, `uint16_t`, and `uint64_t`.
- `<stddef.h>` for `size_t`.

External generation and consumption dependencies:

- `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` emits `POW10_SPLIT_2`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` using `IDX_SIZE = 128` and `MID_INT_SIZE = 256 + 64`.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header only for the mega long-double table configuration.
- `UInt<MID_INT_SIZE>` and `internal::mul_shift_mod_1e9` consume the selected five-limb row during decimal block extraction.

Alternative conversion modes such as dyadic-float calculation, integer calculation, no-table mode, or disabled long-double specialization can bypass this table.

## Risks

- A single incorrect limb can silently produce wrong decimal digits for a narrow long-double exponent/block region.
- Adding or removing a row would desynchronize all subsequent `POW10_SPLIT_2` indices from `POW10_OFFSET_2`.
- Manual edits are high risk because this generated data has no local semantic labels, checksums, or bucket separators.
- Test coverage needs long-double negative-exponent cases that reach buckets `121-123`; generic positive-exponent or double-only tests may never touch this chunk.
- Object size and compile-time cost are sensitive to preserving the compact `uint64_t[5]` initializer shape.

## Unresolved Cross-Chunk References

- The declaration and start of `POW10_SPLIT_2` are outside this chunk at line 35960.
- The immediately preceding and following table entries are outside this chunk but are required for contiguous indexing.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, which define the bucket/block meaning of these rows, are declared near the top of the file outside this chunk.
- The end of `POW10_SPLIT_2` and the header guard terminator are outside this chunk.
- The consumer implementation in `float_to_string.h` and the generator in `ryu_tablegen.py` are outside this source chunk.
