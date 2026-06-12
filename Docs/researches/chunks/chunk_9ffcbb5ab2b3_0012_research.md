# Chunk Research: chunk_9ffcbb5ab2b3_0012

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 27866-30375

## Scope

This chunk is a contiguous middle slice of the generated long-double Ryu "mega table" constants. It lies inside the already-open declaration:

`constexpr uint64_t POW10_SPLIT[][5] = { ... };`

The chunk contains 2,510 initializer rows, each with exactly five unsigned integer literals. It has no declarations of its own, no functions, no macros, no namespace blocks, and no local comments. The first visible row is line 27866, and the last visible row is line 30375; both neighboring rows outside the range are also `POW10_SPLIT` entries, so this chunk is not syntactically standalone.

Relative to the start of the `POW10_SPLIT` initializer body, this range covers table rows 27806 through 30315 inclusive. Based on the visible `POW10_OFFSET` array, the range spans the tail of coarse positive-exponent section 113, all of sections 114 through 117, and the beginning of section 118.

## APIs And Data Defined

- The API surface affected by this chunk is the global `constexpr uint64_t POW10_SPLIT[][5]` table declared near the top of `ryu_long_double_constants.h`.
- The row shape is fixed at five `uint64_t` limbs. Consumers assign a selected row directly into `UInt<MID_INT_SIZE>`, where this header sets `MID_INT_SIZE` to `256 + 64`.
- The chunk does not name individual entries. Rows are addressed only by numeric offsets computed elsewhere.
- The companion constants visible earlier in the file are part of the same contract: `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, `MID_INT_SIZE = 320`, and `POW10_OFFSET[]`.
- The entries in this chunk are positive-exponent table data. Negative-exponent data is stored later in `POW10_SPLIT_2[][5]`, which starts at line 35960 and is outside this chunk.

The key index boundaries intersecting this chunk are:

- `POW10_OFFSET[113] = 27576`; this chunk begins 230 rows into section 113.
- `POW10_OFFSET[114] = 28064`.
- `POW10_OFFSET[115] = 28556`.
- `POW10_OFFSET[116] = 29053`.
- `POW10_OFFSET[117] = 29554`.
- `POW10_OFFSET[118] = 30059`.
- `POW10_OFFSET[119] = 30568`; this chunk ends 256 rows before that next section boundary.

## Control Flow

There is no executable control flow inside this chunk. Runtime behavior is data-driven through table lookup in `sources/llvm-project/libc/src/__support/float_to_string.h`.

When `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` is enabled, `float_to_string.h` includes this header. In table mode, positive-block generation follows this path:

1. `FloatToString<T>::get_positive_block(int block_index)` computes `idx` as `ceil(exponent / IDX_SIZE)` for nonnegative exponents, or `0` for certain negative-but-in-range exponents.
2. It computes `pos_exp = idx * IDX_SIZE`.
3. It reads `POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
4. It uses `TABLE_SHIFT_CONST + pos_exp - exponent` as the shift amount.
5. It passes the mantissa, selected five-limb table value, and shift amount to `internal::mul_shift_mod_1e9`.

This chunk therefore participates whenever the computed positive table index falls in rows 27806-30315. With the offset boundaries above, this means positive exponent coarse indexes 113 through 118 for relevant `block_index` subranges.

## State And Data Effects

- The chunk defines immutable compile-time data only.
- It performs no reads, writes, allocation, synchronization, or initialization logic beyond C++ constant initialization.
- Consumer-visible state is the produced decimal digit block in long-double formatting. A changed row can alter `printf`/conversion output for long double values whose exponent and block index select that row.
- The five limbs are positional. Reordering a row, dropping a row, changing one literal, or changing the row count before this chunk shifts every later index and corrupts lookups even if the file still compiles.
- All literals in the requested range match the expected row pattern of five unsigned integer constants followed by a comma.

## Dependencies

- `hdr/stdint_proxy.h` supplies fixed-width integer types used by the constants.
- `<stddef.h>` supplies `size_t` for the nearby size constants.
- `float_to_string.h` is the main visible consumer. It includes this header only under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- `FloatToString<T>::get_positive_block` depends on `POW10_OFFSET`, `IDX_SIZE`, `TABLE_SHIFT_CONST`, `MID_INT_SIZE`, and `POW10_SPLIT` agreeing with each other.
- `internal::mul_shift_mod_1e9`, `UInt<MID_INT_SIZE>`, mantissa extraction, and exponent normalization in `float_to_string.h` determine how these limbs become base-1e9 decimal output blocks.
- The generated constants are part of LLVM libc's Ryu Printf implementation for long double conversion; correctness depends on the generator or upstream source data, which is not present in this chunk.

## Risks And Invariants

- The primary invariant is exact table fidelity. The numbers are opaque generated constants; local inspection cannot reconstruct or validate their mathematical origin.
- `POW10_OFFSET` must continue to point to the correct row boundaries in `POW10_SPLIT`. Inserting or deleting a row in this chunk would silently misalign every later lookup.
- Each row must retain exactly five `uint64_t`-compatible unsigned literals. Consumers expect assignment into a 320-bit integer representation.
- The chunk starts and ends mid-table. Standalone parsers, formatters, or validators must include surrounding chunks to see the declaration, opening brace, closing brace, and semicolon.
- The chunk crosses multiple coarse `idx` regions. A bad value near a `POW10_OFFSET` boundary can affect a different exponent bucket than surrounding rows.
- Because this table is enabled by a compile-time flag and is described as a multi-megabyte performance table, normal builds may not exercise it unless tests explicitly enable `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- The constants live in the global namespace because this header is included before `float_to_string.h` opens `LIBC_NAMESPACE_DECL`. Moving them into a namespace would require consumer changes.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT`, the preceding constants, and rows 0-27805 are outside this requested range.
- Rows 30316 through the end of `POW10_SPLIT` are outside this requested range, including the closure of the positive table before line 35960.
- The full `POW10_OFFSET` table is needed to prove every `idx` section has the intended length; this chunk only reveals the data rows.
- The later `POW10_SPLIT_2`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` negative-exponent table contracts are outside this chunk.
- The generator or upstream derivation for these numeric constants is not visible, so mathematical correctness of individual five-limb rows remains unresolved here.
- Long-double formatting call sites and tests that enable the mega-table path are outside this chunk; this report only identifies the table contract and consumer lookup path.
