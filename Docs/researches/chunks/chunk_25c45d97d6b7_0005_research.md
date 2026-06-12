# Chunk Research: chunk_25c45d97d6b7_0005

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 10255-12776

## Scope And Role

This chunk is a middle slice of LLVM libc's generated long-double Ryu constant table. It contains only initializer rows for `constexpr uint64_t POW10_SPLIT[][5]`, declared earlier at line 59. The requested range starts at table row line 10255 and ends at line 12776, so it is not a standalone declaration and has no local opening or closing syntax.

Each visible line is one five-limb unsigned integer initializer of the form `{uint64_t, uint64_t, uint64_t, uint64_t, uint64_t}`. The chunk covers 2,522 consecutive rows, approximately `POW10_SPLIT[10195]` through `POW10_SPLIT[12716]` if counting the first initializer at line 60 as index 0.

The table is used by long-double float-to-decimal conversion in table mode. It stores precomputed split pieces of decimal power data so conversion code can fetch a bounded-width `UInt<MID_INT_SIZE>` value rather than calculating the same value at runtime.

## APIs And Data Defined

- This chunk does not introduce a new C++ symbol; it contributes rows to the already-open `POW10_SPLIT[][5]` array.
- The array element type is `uint64_t[5]`, matching `MID_INT_SIZE = (256 + 64)` from the file header.
- The visible rows are numeric data only. There are no function definitions, macros, comments, type declarations, namespaces, or preprocessor branches in this range.
- Values use unsigned integer suffixes (`u`) and are intended to initialize 64-bit limbs. Many rows have five nonzero limbs, while occasional rows contain trailing zero limbs where the represented value fits in fewer limbs.
- The surrounding header also defines `TABLE_SHIFT_CONST = 120`, `IDX_SIZE = 128`, and `POW10_OFFSET[]`; those constants define how consumers locate entries in this table.

## Control Flow

There is no executable control flow inside the chunk. The implied consuming flow is visible in `sources/llvm-project/libc/src/__support/float_to_string.h`:

1. Long-double formatting computes a coarse positive exponent index as `idx = ceil(exponent / IDX_SIZE)` for nonnegative exponent regions.
2. It computes `pos_exp = idx * IDX_SIZE`.
3. In table mode, it loads `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
4. It uses `TABLE_SHIFT_CONST + pos_exp - exponent` as the shift amount.
5. It passes the mantissa, loaded table value, and shift amount into `internal::mul_shift_mod_1e9` to produce a 9-digit decimal block.

This chunk can therefore affect any positive-exponent long-double conversion whose `POW10_OFFSET[idx] + block_index` lands between the visible table indices. It does not participate in the negative-exponent path, which uses `POW10_SPLIT_2`.

## State And Data Effects

- The chunk defines immutable compile-time data. It performs no reads, writes, allocation, locking, I/O, or mutation.
- At runtime, the data is read as part of decimal digit extraction for long-double formatting.
- The state modeled by each row is a precomputed multi-precision integer fragment. Consumers treat the five limbs as a `UInt<MID_INT_SIZE>` value and then multiply/shift it against the floating-point mantissa.
- Correctness depends on exact row order. There is no per-row label, so `POW10_OFFSET[]` and `block_index` identify entries only by array position.

## Dependencies

- `hdr/stdint_proxy.h` supplies the fixed-width integer types used by the table declaration.
- `<stddef.h>` supplies `size_t` for the file-level constants.
- `float_to_string.h` includes this header and depends on `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET[]`, and `POW10_SPLIT`.
- `POW10_OFFSET[]` is the indexing map for the positive table. It must remain synchronized with the number and ordering of rows in `POW10_SPLIT`.
- The alternative calculation paths in `float_to_string.h` (`LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT` and `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`) bypass this precomputed table; this chunk matters when table mode is selected.
- The later `POW10_SPLIT_2[][5]` table, beginning at line 35960, serves the negative-exponent path and is separate from this chunk.

## Risks And Invariants

- The primary invariant is bit-exact generated data. A single wrong limb can produce incorrect decimal digits while leaving the program well-formed and likely compiling cleanly.
- Row order is as important as row content. Inserting, deleting, sorting, or rewrapping rows without updating `POW10_OFFSET[]` would shift every later lookup.
- The chunk starts and ends mid-array. Local syntax validation of only this range is impossible because the declaration begins before line 10255 and closes much later at line 35958.
- The five-limb shape must remain consistent. Adding or removing a limb from any row would break the initializer contract or corrupt the represented `UInt<MID_INT_SIZE>` value.
- The `u` suffixes and unsigned interpretation matter. Treating large literals as signed or narrowing them would be unsafe for values above signed 64-bit range.
- Because the table is generated-style data, manual review cannot easily prove mathematical correctness. Regression tests for long-double formatting and generator/source-of-truth checks are the practical validation mechanisms.
- Trailing zero limbs are expected for some rows and should not be normalized away unless the entire table format and offsets are regenerated consistently.

## Unresolved Cross-Chunk References

- The `POW10_SPLIT` declaration, constants, include guard, and indexing arrays are before this chunk.
- The beginning of this logical table is before line 10255; many earlier rows are required for correct `POW10_OFFSET[]` indexing.
- The continuation and closing brace of `POW10_SPLIT` are after line 12776, with the table closing at line 35958.
- The negative-exponent table `POW10_SPLIT_2` and its offsets are outside this range.
- The exact generator or script that produced these constants is not visible in this chunk.
- End-to-end behavior depends on conversion logic in `float_to_string.h`, especially `get_positive_block`, `mul_shift_mod_1e9`, and long-double format-specific parameters outside this source slice.
