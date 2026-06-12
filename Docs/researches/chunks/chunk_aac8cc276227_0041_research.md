# Chunk Research: chunk_aac8cc276227_0041

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 101367-103877

## Scope

This chunk is a contiguous interior slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` initializer in `ryu_long_double_constants.h`. It contains 2,511 table rows. Counting from the start of `POW10_SPLIT_2` at line 35960, these rows correspond to 0-based table entries `65406..67916`.

The first row in this chunk is:

```cpp
{5828194946883323773u, 1841725562661628116u, 2713418418050213584u, 5921908678356033868u, 1470269u},
```

The last row in this chunk is:

```cpp
{11177257373022239178u, 8845752170773120002u, 14257796035864337628u, 3562241969200875662u, 3250405u},
```

## APIs And Data Shape

The chunk does not define functions, classes, macros, or named APIs by itself. Its public surface is participation in the file-scope `constexpr uint64_t POW10_SPLIT_2[][5]` array.

Each entry is five unsigned 64-bit limbs used to materialize a fixed-width `UInt<MID_INT_SIZE>` value, with `MID_INT_SIZE == 320` for this long-double specialization. The table is selected by `float_to_string.h` table mode for negative binary exponents. The relevant lookup is:

```cpp
const uint32_t p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx];
val = POW10_SPLIT_2[p];
```

Because `POW10_SPLIT_2` is declared with an inferred first dimension, this chunk's correctness depends on row order and total row count rather than local symbolic labels.

## Control Flow

There is no local control flow inside this chunk. Control enters indirectly through `FloatToString<...>::get_negative_block` in `sources/llvm-project/libc/src/__support/float_to_string.h`.

The consumer flow is:

1. Use `idx = -exponent / IDX_SIZE`, where `IDX_SIZE == 128`.
2. Return zero if `block_index < MIN_BLOCK_2[idx]`.
3. Compute `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. Return zero if `p >= POW10_OFFSET_2[idx + 1]`.
5. Load `POW10_SPLIT_2[p]` and pass it to `internal::mul_shift_mod_1e9`.

This chunk's `POW10_SPLIT_2` entries are therefore reached only in table mode, only for negative exponents, and only after the `MIN_BLOCK_2` lower-bound and `POW10_OFFSET_2[idx + 1]` upper-bound checks accept the requested decimal block.

## State And Index Coverage

This chunk is immutable compile-time state. It does not mutate any process state and has no initialization side effects beyond static constant data emission.

The covered `POW10_SPLIT_2` indexes overlap these `POW10_OFFSET_2` regions:

| `idx` | table range | coverage in this chunk | `MIN_BLOCK_2[idx]` |
|---:|---:|---:|---:|
| 113 | `65045..66187` | tail `65406..66187` | 479 |
| 114 | `66188..67339` | full region | 484 |
| 115 | `67340..68501` | full region | 488 |
| 116 | `68502..69673` | prefix `68502..67916` | 492 |

For accepted lookups in these regions, the external decimal `block_index` maps to a table offset as `block_index = p - POW10_OFFSET_2[idx] + MIN_BLOCK_2[idx]`. This means the chunk starts partway through the `idx == 113` block sequence and ends partway through the `idx == 116` sequence.

## Dependencies

Direct dependencies in this header:

- `hdr/stdint_proxy.h` for fixed-width integer aliases such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` for `size_t`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` constants defined earlier in the same file.
- `POW10_OFFSET_2` and `MIN_BLOCK_2`, also defined earlier in the same file, to address `POW10_SPLIT_2`.

Consumer dependencies visible from `float_to_string.h`:

- `UInt<MID_INT_SIZE>` must accept five-limb rows from this table.
- `internal::mul_shift_mod_1e9` consumes the selected table value and the computed shift.
- Compile-time options decide whether this table is used. `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-table modes bypass this exact lookup.

## Risks

- Off-by-one or row-order corruption in this chunk would silently redirect many negative-exponent long-double digit blocks because rows are addressed by dense numeric offsets, not named entries.
- Boundary rows are cross-chunk sensitive. The first row is not the start of a `POW10_OFFSET_2` region, and the last row is not the end of one.
- The table relies on every row containing exactly five `uint64_t`-compatible literals. A missing literal, extra literal, missing comma, or accidental signed/non-unsigned suffix change would affect compile-time parsing or value materialization.
- Values in the fifth limb are often much smaller than 64 bits, but they are still significant high limbs. Treating them as padding would corrupt the reconstructed 320-bit constants.
- Because this table is generated numeric data, local review cannot prove mathematical correctness; verification must compare against the generator or against high-precision conversion tests.

## Unresolved Cross-Chunk References

- Rows before line 101367 complete the beginning of the `idx == 113` `POW10_OFFSET_2` region (`65045..65405`), so the start of this chunk cannot be validated as a region boundary in isolation.
- Rows after line 103877 complete the remainder of the `idx == 116` region (`67917..69673`), so the end of this chunk cannot be validated as a region boundary in isolation.
- The generation algorithm for `POW10_SPLIT_2` is not present in this chunk. Cross-file or upstream generator research is needed to prove that each five-limb row is the expected scaled power-of-ten reciprocal/power fragment.
- The exact call sites that instantiate the long-double specialization are outside this chunk. This report observes the table-mode consumer in `float_to_string.h`, but not all build configurations that select or bypass it.
