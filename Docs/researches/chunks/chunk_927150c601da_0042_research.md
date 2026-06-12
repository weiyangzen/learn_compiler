# Chunk Research: chunk_927150c601da_0042

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 103878-106388

## Scope

This chunk is a contiguous data-only slice inside the generated `constexpr uint64_t POW10_SPLIT_2[][5]` table. The table starts at line 35960, so this line range corresponds to table entries approximately `POW10_SPLIT_2[67917]` through `POW10_SPLIT_2[70427]`.

Every line in the range is a five-limb unsigned integer initializer of the form:

```cpp
{ limb0u, limb1u, limb2u, limb3u, limb4u },
```

The values are 64-bit limbs except that the final limb is commonly much smaller, reflecting the high limb of a fixed-width multi-precision constant. There are no declarations, functions, macros, namespace transitions, comments, or closing delimiters in this chunk.

## APIs And Data Provided

The chunk contributes rows to `POW10_SPLIT_2`, one of the long-double Ryu conversion tables declared in this header. It is not an API by itself, but it is part of the header-level constant data consumed by `float_to_string.h`.

Relevant surrounding constants outside this chunk:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 256 + 64`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT_2[][5]`

Each row is loadable as a `UInt<MID_INT_SIZE>`-sized value through assignment from a five-element `uint64_t` initializer. The chunk therefore supplies precomputed large integer constants for table-mode negative-exponent decimal block extraction.

## Control Flow

There is no local control flow in this chunk. Its control-flow relevance is entirely through table lookup in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The negative-exponent table-mode path computes:

```cpp
idx = -exponent / IDX_SIZE;
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

Before loading from `POW10_SPLIT_2`, the caller returns zero when `block_index < MIN_BLOCK_2[idx]` or when `p >= POW10_OFFSET_2[idx + 1]`. This chunk can be reached only when `p` falls in the covered entry interval. The loaded value is then used by `mul_shift_mod_1e9(mantissa, val, shift_amount)` to compute a decimal digit block.

Other helper paths use the same offset metadata to decide when remaining negative blocks are all zero and how many zero blocks appear after the decimal point.

## State And Invariants

The chunk is immutable `constexpr` state. Correctness depends on several cross-table invariants:

- `POW10_OFFSET_2` must map each exponent bucket to the correct contiguous subrange in `POW10_SPLIT_2`.
- `MIN_BLOCK_2` must match omitted leading zero blocks for the same exponent buckets.
- Each row must contain exactly five unsigned limbs, matching `MID_INT_SIZE = 320`.
- Row order is semantically significant; consumers index by computed offset rather than by named constants.
- The table must remain contiguous across chunk boundaries. There is no local marker that would allow this chunk to be reordered or independently validated.

The values in this range are heterogeneous high-precision constants; no monotonic or obvious per-line pattern is visible locally.

## Dependencies

Direct dependencies visible from the enclosing header:

- `hdr/stdint_proxy.h` for fixed-width integer types.
- `<stddef.h>` for `size_t`.

Runtime/compile-time consumers outside the chunk:

- `sources/llvm-project/libc/src/__support/float_to_string.h`, especially table-mode negative-exponent conversion for long double.
- `UInt<MID_INT_SIZE>` construction/assignment from the five-limb table row.
- `internal::mul_shift_mod_1e9`, which consumes the loaded multi-precision value.

Build configuration affects whether this table is used. Calculation modes guarded by options such as `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, and no-table/specialized long-double modes may bypass or replace direct table lookup.

## Risks

- A single altered limb can silently corrupt decimal conversion for a narrow long-double exponent/block region.
- Insertions or deletions in this table shift all later indices and would desynchronize `POW10_OFFSET_2` from `POW10_SPLIT_2`.
- Because this chunk contains no local metadata, reviewers cannot verify the intended exponent buckets from the chunk alone.
- The large generated table is expensive to audit manually; validation should come from generator reproducibility and conversion tests covering long-double negative exponents.
- The header has very large compile-time data. Any accidental type widening, missing `u` suffix, or row-shape change could affect compile time, object size, or overload selection.

## Unresolved Cross-Chunk References

- The declaration and start of `POW10_SPLIT_2` are outside this chunk at line 35960.
- The table entries immediately before and after this range are outside the chunk and are required to preserve contiguous indexing.
- The meaning of covered indices `67917-70427` depends on `POW10_OFFSET_2` and `MIN_BLOCK_2`, both declared near the top of the file outside this chunk.
- The table terminator and any later declarations are outside this chunk.
- The generator or source-of-truth for these constants is not visible in this chunk.
