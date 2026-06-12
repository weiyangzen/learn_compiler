# Chunk Research: chunk_7a3b3594b276_0023

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 55995-58517

## Scope

This chunk is a data-only slice of LLVM libc's long-double Ryu/printf constant header. It contains 2,523 initializer rows from the middle of:

```c++
constexpr uint64_t POW10_SPLIT_2[][5] = {
```

The table itself starts at line 35960 and continues until line 120476. This chunk covers table indices 20034-22556, where each index is a five-limb `uint64_t` record used by table-mode floating-point-to-decimal conversion for powers related to negative binary exponents.

The range starts in the middle of offset group `idx == 62`, includes all rows for groups `idx == 63` and `idx == 64`, and ends in the middle of group `idx == 65`:

- `idx == 62`: table range 19970-20604, chunk-visible subrange 20034-20604, exponent bucket `-7936`
- `idx == 63`: table range 20605-21250, fully visible, exponent bucket `-8064`
- `idx == 64`: table range 21251-21905, fully visible, exponent bucket `-8192`
- `idx == 65`: table range 21906-22570, chunk-visible subrange 21906-22556, exponent bucket `-8320`

## APIs And Data Defined

- This chunk contributes rows to the public constexpr table `POW10_SPLIT_2`, declared as `uint64_t[][5]`.
- No new function, class, macro, namespace, type alias, include, guard, or named constant begins in this line range.
- Each row has exactly five unsigned integer literals. The first four limbs are usually full-width 64-bit chunks; the fifth limb is generally much smaller and appears to carry the high residual bits for the fixed-width integer used by the conversion table.
- The rows are consumed as complete `UInt<MID_INT_SIZE>` values, with `MID_INT_SIZE` defined earlier in the same header as `(256 + 64)`.
- The surrounding long-double header also defines `TABLE_SHIFT_CONST == 120`, `IDX_SIZE == 128`, `POW10_OFFSET_2[130]`, and `MIN_BLOCK_2[130]`. Those arrays provide the indexing contract for this slice but are outside the requested lines.

The visible entries are not self-describing. Their semantic meaning comes from the companion offset arrays:

```c++
p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]
val = POW10_SPLIT_2[p]
```

For this chunk, `MIN_BLOCK_2[62..65]` is `261, 265, 270, 274`, and `POW10_OFFSET_2[62..66]` bounds the visible groups as `19970, 20605, 21251, 21906, 22571`.

## Control Flow

There is no runtime control flow in this chunk. It is a contiguous initializer-list segment.

The relevant consuming control flow is in `sources/llvm-project/libc/src/__support/float_to_string.h` when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is enabled:

1. `float_to_string.h` includes `ryu_long_double_constants.h`.
2. Long-double conversion computes an exponent bucket with `idx = -exponent / IDX_SIZE`.
3. For a requested negative decimal block, it rejects blocks before `MIN_BLOCK_2[idx]`.
4. It computes table index `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
5. It rejects `p >= POW10_OFFSET_2[idx + 1]` as all-zero trailing output.
6. It loads `POW10_SPLIT_2[p]` and passes the value to `mul_shift_mod_1e9` with a shift derived from `TABLE_SHIFT_CONST`.

For rows in this chunk, that means execution reaches these entries only for negative-exponent long-double decimal block extraction in table mode, and only when the selected `idx` is 62, 63, 64, or 65.

## State And Data Effects

- The chunk has no mutable state and performs no I/O, allocation, branching, or arithmetic by itself.
- It increases compile-time and binary data size through a large `constexpr` lookup table.
- The data affects decimal digits emitted by long-double formatting. A single corrupted literal can produce wrong digit blocks for a narrow range of long-double values and requested decimal block positions.
- Rows with leading zero limbs appear near the end of the requested range, starting at line 58511. These are still valid table entries; zero low limbs are part of the generated multi-limb representation and should not be treated as missing data.
- Because rows are selected by numeric index rather than named symbol, insertion, deletion, or reordering in this chunk would shift all later `p` mappings unless `POW10_OFFSET_2` is regenerated consistently.

## Dependencies

- Depends on `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`, both included at the top of the header outside this chunk.
- Depends on earlier constants in the same file: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.
- Consumed by `sources/llvm-project/libc/src/__support/float_to_string.h` under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- Runtime arithmetic consumers include `UInt<MID_INT_SIZE>`, `internal::mul_shift_mod_1e9`, and long-double `FloatToString` block-generation paths in `float_to_string.h`.
- The data is parallel in purpose to the smaller `POW10_SPLIT_2` table in `sources/llvm-project/libc/src/__support/ryu_constants.h`, but this long-double table uses five limbs and much larger offset ranges.

## Risks And Invariants

- Row shape is an invariant: every initializer must contain exactly five unsigned integer constants compatible with `uint64_t`.
- Index continuity is critical. The first visible row is table index 20034, not a standalone subtable element.
- The chunk boundaries cut through generated groups. Earlier rows for `idx == 62` and later rows for `idx == 65` are outside this report.
- `POW10_OFFSET_2` must remain monotonic and aligned with the physical row order. For this chunk, offsets 19970, 20605, 21251, 21906, and 22571 must continue to bracket the relevant groups.
- `MIN_BLOCK_2` must stay aligned with the same `idx` values. If `MIN_BLOCK_2[62..65]` changes without regenerating the rows, `block_index` maps to the wrong power split.
- The fifth limb values are small relative to `uint64_t`, but they are still part of a 320-bit representation. Narrowing or changing the declared table width would be unsafe.
- Most build tests would only catch syntax or type errors. Numeric corruption requires formatting tests that exercise long-double values whose negative exponent buckets land in 62-65.
- Manual edits are high risk. This appears generated and should be regenerated from the upstream table generator or source constants rather than hand-maintained.

## Unresolved Cross-Chunk References

- The table declaration, header guard, includes, and companion indexing constants are before line 55995.
- Rows for `POW10_SPLIT_2` indices 19970-20033, the beginning of `idx == 62`, are immediately before this chunk.
- Rows for `POW10_SPLIT_2` indices 22557-22570, the remainder of `idx == 65`, are immediately after this chunk.
- The closing brace of `POW10_SPLIT_2` is far after this chunk at line 120476.
- The exact generator or proof source for these numeric constants is not visible in this chunk.
- The report cannot validate numeric correctness of the 2,523 constants from local structure alone; correctness depends on the external Ryu table-generation process and cross-checking with long-double formatting tests.
