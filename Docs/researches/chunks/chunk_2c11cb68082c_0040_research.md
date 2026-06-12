# Chunk Research: chunk_2c11cb68082c_0040

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 98855-101366

## Scope

This chunk is a data-only slice inside LLVM libc's long-double Ryu constants header. It contains 2,512 initializer rows from the middle of:

```c++
constexpr uint64_t POW10_SPLIT_2[][5] = {
```

The table declaration starts at line 35960 and the first row starts at line 35961, so this line range corresponds to `POW10_SPLIT_2` table indices 62894-65405. Every visible line is a five-limb unsigned integer initializer:

```c++
{ limb0u, limb1u, limb2u, limb3u, limb4u },
```

The range starts in the middle of exponent bucket `idx == 111`, includes all of `idx == 112`, and ends in the middle of `idx == 113`:

- `idx == 111`: table range 62790-63911, chunk-visible subrange 62894-63911, exponent bucket `-14208`
- `idx == 112`: table range 63912-65044, fully visible, exponent bucket `-14336`
- `idx == 113`: table range 65045-66187, chunk-visible subrange 65045-65405, exponent bucket `-14464`

No declarations, functions, macros, namespaces, comments, or table delimiters begin or end in the requested lines.

## APIs And Data Defined

- This chunk contributes rows to the header-level `constexpr uint64_t POW10_SPLIT_2[][5]` table.
- It does not define an independently named API. Consumers reach these constants only by computed numeric index.
- Each row has exactly five unsigned integer literals compatible with `uint64_t`.
- The first four limbs are 64-bit chunks of a generated fixed-width integer; the fifth limb is commonly much smaller and represents the high residual limb.
- The rows are consumed as values assignable into `UInt<MID_INT_SIZE>`, where `MID_INT_SIZE` is defined earlier in this header as `(256 + 64)`.

The semantic meaning of each row is provided by companion arrays outside this chunk:

```c++
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]
val = POW10_SPLIT_2[p]
```

For the bucket portions visible here, `MIN_BLOCK_2[111..113]` is `471, 475, 479`, and `POW10_OFFSET_2[111..114]` is `62790, 63912, 65045, 66188`.

## Control Flow

There is no local runtime control flow in this chunk. It is a contiguous initializer-list segment.

The relevant consuming control flow is in `sources/llvm-project/libc/src/__support/float_to_string.h`, in the table-mode negative-exponent path for floating-point-to-decimal conversion:

1. `FloatToString<T>::get_negative_block` runs when the adjusted binary exponent is negative.
2. It computes `idx = -exponent / IDX_SIZE`, with `IDX_SIZE == 128`.
3. It returns zero if `block_index < MIN_BLOCK_2[idx]`.
4. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It returns zero if `p >= POW10_OFFSET_2[idx + 1]`.
6. It loads `val = POW10_SPLIT_2[p]`.
7. It calls `internal::mul_shift_mod_1e9(mantissa, val, shift_amount)` using `TABLE_SHIFT_CONST == 120` to extract a nine-digit decimal block.

Rows in this chunk are reachable only when the computed `p` lands in 62894-65405. That corresponds to negative long-double exponent buckets 111-113 and only the block-index subranges selected by `MIN_BLOCK_2` and `POW10_OFFSET_2`.

## State And Data Effects

- The chunk is immutable compile-time data.
- It performs no I/O, allocation, branching, arithmetic, or mutation by itself.
- It contributes to binary size and compile-time parsing cost through the large `constexpr` table.
- The data affects emitted decimal digit blocks for long-double formatting in table mode. A single incorrect limb can produce wrong decimal output for a narrow exponent/block region.
- Row order is part of the state contract. Consumers do not identify rows by name, so insertion, deletion, or reordering would shift later flat indices and desynchronize the table from `POW10_OFFSET_2`.
- Leading zero limbs are valid where they occur. They represent low zero limbs in the generated multi-precision value, not absent data.

## Dependencies

- Depends on `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`, both included near the top of the header.
- Depends on earlier constants in the same header: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.
- Consumed by `sources/llvm-project/libc/src/__support/float_to_string.h` through `POW10_SPLIT_2[p]`.
- Runtime arithmetic consumers include `UInt<MID_INT_SIZE>` and `internal::mul_shift_mod_1e9`.
- The surrounding file also contains `POW10_SPLIT`, the positive-exponent companion table, and a smaller non-long-double analogue exists in `sources/llvm-project/libc/src/__support/ryu_constants.h`.
- Build configuration can bypass this table through calculation modes such as dyadic-float or integer-calculation paths; direct lookup is relevant to the table-backed long-double path.

## Risks And Invariants

- Row shape is an invariant: every initializer must contain exactly five unsigned integer constants.
- Index continuity is critical. The first visible row is `POW10_SPLIT_2[62894]`, not a standalone subtable entry.
- The chunk boundaries cut through generated groups. The start of `idx == 111` is before this chunk, and the end of `idx == 113` is after it.
- `POW10_OFFSET_2` must remain monotonic and aligned with physical row order. For this chunk, offsets `62790`, `63912`, `65045`, and `66188` bracket the visible buckets.
- `MIN_BLOCK_2` must stay aligned with the same `idx` values. If entries `471`, `475`, or `479` change without regenerating the table, `block_index` maps to the wrong split constant.
- The fifth limb is often small, but it is still semantically part of the 320-bit representation. Narrowing the row type or dropping high limbs would corrupt conversion.
- Manual edits are high risk because the values have no local arithmetic pattern that can be audited by inspection.
- Syntax-only build coverage would not prove numeric correctness. Useful validation needs long-double formatting tests that exercise negative exponent buckets 111-113 and block indices mapping into 62894-65405.

## Unresolved Cross-Chunk References

- The header guard, includes, table metadata, and `POW10_SPLIT_2` declaration are before line 98855.
- Rows for `POW10_SPLIT_2` indices 62790-62893, the beginning of `idx == 111`, are immediately before this chunk.
- Rows for `POW10_SPLIT_2` indices 65406-66187, the remainder of `idx == 113`, are immediately after this chunk.
- Later `idx` groups and the closing brace of `POW10_SPLIT_2` are outside this chunk.
- The generator or proof source for these numeric constants is not visible in the requested lines.
- This report cannot independently validate the 2,512 numeric constants; correctness depends on the external table-generation process and cross-checking against long-double conversion tests.
