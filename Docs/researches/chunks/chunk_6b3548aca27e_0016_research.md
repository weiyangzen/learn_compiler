# Chunk Research: chunk_6b3548aca27e_0016

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 38098-40696

## Scope

This chunk is a data-only middle slice of LLVM libc's long-double Ryu constant header. It lies inside the declaration:

`constexpr uint64_t POW10_SPLIT_2[][5] = { ... }`

The requested range contains 2,599 consecutive table rows. Because `POW10_SPLIT_2` starts at line 35961 with table index 0, this chunk covers table indices 2137 through 4735 inclusive. The chunk begins and ends in the middle of the same initializer list; it does not include the declaration line, the closing brace, the include guard, or any consuming code.

Each visible row has exactly five `uint64_t` limbs, written as unsigned decimal literals with `u` suffixes. Many rows are full-width five-limb constants; periodic rows contain leading zero limbs or very small low limbs, reflecting generated multiprecision values rather than control structure.

## APIs And Data Defined

The API surface exposed by this chunk is a contiguous subset of `POW10_SPLIT_2`, the large lookup table used by the table-driven floating-to-decimal conversion path for long doubles when `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE` includes this header from `float_to_string.h`.

Related constants defined outside this chunk but required to interpret these rows are:

- `TABLE_SHIFT_CONST = 120`.
- `IDX_SIZE = 128`.
- `MID_INT_SIZE = 256 + 64`, meaning consumers expect 320-bit intermediate integer values.
- `POW10_OFFSET_2[130]`, which maps exponent buckets to ranges in `POW10_SPLIT_2`.
- `MIN_BLOCK_2[130]`, which maps exponent buckets to the first valid decimal block index.

The chunk itself does not introduce named per-row symbols. Consumers reach a row by computing an array index, so any row's semantic identity is positional. For example, an entry at source line `L` in this chunk corresponds to `POW10_SPLIT_2[L - 35961]`.

## Control Flow

There is no executable control flow in this range. Runtime control flow appears in `float_to_string.h`, where the table path computes:

- `idx = -exponent / IDX_SIZE`.
- It rejects a requested decimal block before `MIN_BLOCK_2[idx]`.
- It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- It rejects `p >= POW10_OFFSET_2[idx + 1]`.
- It loads `val = POW10_SPLIT_2[p]`.

This chunk therefore influences conversion behavior only through the value returned for indices 2137-4735. If the computed `p` lands in this range, the five limbs here feed the later multiply/shift/modulo operation that extracts a base-1e9 decimal block.

The same offset tables are also used by the table-backed `is_lowest_block` and `zero_blocks_after_point` logic. Those functions do not inspect individual limbs, but they depend on the same positional contract between `POW10_OFFSET_2`, `MIN_BLOCK_2`, and the full `POW10_SPLIT_2` table.

## State

The chunk defines immutable compile-time state only:

- A contiguous 320-bit lookup-table segment, represented as five 64-bit words per row.
- Positional table state for long-double negative-power/block calculations.
- Generated numeric constants that must remain exactly aligned with the offset arrays.

There is no mutable state, no static initialization with side effects, no allocation, and no I/O. The values become part of the compiled binary only for configurations that include the mega long-double table.

The visible data has several recurring structural patterns:

- Full five-limb rows such as the first visible entry at line 38098.
- Runs where the first limb, then multiple leading limbs, are zero.
- Small seed-like rows with only low limbs populated, followed by full generated rows.
- Periodic terminal-looking rows such as entries ending with `244140u`, but the chunk continues after them, so these are internal pattern boundaries, not the end of the table.

## Dependencies

Direct dependencies for this header are minimal:

- `hdr/stdint_proxy.h` supplies fixed-width integer typedefs such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.
- The include guard `LLVM_LIBC_SRC___SUPPORT_RYU_LONG_DOUBLE_CONSTANTS_H` wraps the full file outside this chunk.

Semantic dependencies are broader:

- `float_to_string.h` includes this header only under `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- The table must match the Ryu Printf algorithm assumptions documented in `float_to_string.h`.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` define the valid index ranges into `POW10_SPLIT_2`.
- `TABLE_SHIFT_CONST` and `MID_INT_SIZE` define how loaded rows are shifted and multiplied by the floating-point mantissa.
- `UInt<MID_INT_SIZE>` conversion from a five-limb initializer must preserve the table limb ordering expected by `UInt`.

## Risks And Invariants

- Positional integrity is the main invariant. Inserting, deleting, sorting, or wrapping a row incorrectly changes every following `p` lookup.
- Numeric fidelity is critical. A single wrong digit in any literal compiles normally but can produce incorrect decimal output for long-double values whose exponent/block lookup reaches that row.
- The array dimension is inferred for the first axis. The compiler verifies each row has five limbs, but it does not verify that the total row count matches `POW10_OFFSET_2[129]` or that chunk-local boundaries align with exponent buckets.
- This range starts at table index 2137 and ends at 4735, both in the middle of the larger `POW10_SPLIT_2` initializer. Any standalone validation must include neighboring chunks and the offset arrays.
- Large decimal literals use `u` suffixes rather than `ULL`. In this C++ context they are intended to fit `uint64_t`; changing suffixes or types could alter diagnostics or overload behavior in other contexts.
- Many leading-zero rows are intentional sparse high/low limb representations. Cleanup scripts or compression passes must not treat them as missing data.
- Regenerating only this chunk is risky unless the exact same generator and full-table offsets are used, because visible rows are not self-describing.

## Unresolved Cross-Chunk References

- Lines before 38098 contain the start of `POW10_SPLIT_2`, including indices 0-2136 and the declaration line at 35960.
- Lines after 40696 contain the continuation of `POW10_SPLIT_2`, including indices 4736 through the table end at line 120476.
- The header-level constants `POW10_OFFSET_2`, `MIN_BLOCK_2`, `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` are defined near the top of the file, outside this chunk.
- The consuming algorithms, including `get_table_negative` table mode, `is_lowest_block`, and `zero_blocks_after_point`, live in `sources/llvm-project/libc/src/__support/float_to_string.h`, outside this source file.
- The generator or proof source for these constants is not visible in the chunk, so correctness must be established against the full generated table and LLVM libc's long-double conversion tests.
