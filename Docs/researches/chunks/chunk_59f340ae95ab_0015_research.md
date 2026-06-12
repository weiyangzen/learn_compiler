# Chunk Research: chunk_59f340ae95ab_0015

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 35391-38097

## Scope

This chunk is a table-only slice of LLVM libc's long-double Ryu conversion constants. It contains:

- Lines 35391-35957: the tail of `constexpr uint64_t POW10_SPLIT[][5]`, covering table rows 35331-35897 by zero-based position.
- Line 35958: the closing `};` for `POW10_SPLIT`.
- Lines 35960-38097: the declaration and first 2,137 rows of `constexpr uint64_t POW10_SPLIT_2[][5]`, covering rows 0-2136 by zero-based position.

There are no functions, classes, branches, loops, macros, namespaces, or runtime side effects in this range. The observable behavior is entirely through consumers that include this header and index these `constexpr` arrays.

## APIs And Data Provided

The chunk contributes to two header-level constant arrays:

- `POW10_SPLIT[][5]`: a primary table of 320-bit split power-of-10 multipliers, represented as five `uint64_t` limbs per row. The table is declared earlier at line 59 and closed in this chunk at line 35958. The total row count observed for this table is 35,898.
- `POW10_SPLIT_2[][5]`: a secondary table of 320-bit split multipliers for negative-exponent/fractional decimal blocks. This chunk opens the table at line 35960 and provides rows 0-2136 of an 84,515-row initializer that continues far beyond this chunk.

The arrays are part of the include-time constant API of the header. `float_to_string.h` includes this file and, when table mode is enabled, reads these arrays directly. Since the arrays have deduced first dimensions, the initializer row count is part of the implicit contract: offset tables elsewhere in the same file must remain consistent with the actual number and ordering of rows.

## Control Flow

This chunk has no local control flow. Consumer control flow in `sources/llvm-project/libc/src/__support/float_to_string.h` determines whether these rows are used:

- For positive blocks, `get_positive_block` computes `idx` from the binary exponent using `IDX_SIZE == 128`, then reads `POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
- For negative blocks, `get_negative_block` computes `idx = -exponent / IDX_SIZE`, skips blocks below `MIN_BLOCK_2[idx]`, computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`, bounds-checks against `POW10_OFFSET_2[idx + 1]`, then reads `POW10_SPLIT_2[p]`.
- `is_lowest_block` uses the same `POW10_OFFSET_2` and `MIN_BLOCK_2` relationship to decide when all later fractional blocks are zero.

The constants selected from this chunk are then passed to `internal::mul_shift_mod_1e9(...)` with `TABLE_SHIFT_CONST == 120` to produce one base-1e9 decimal digit block.

## State And Invariants

This chunk stores immutable compile-time state only.

Important local invariants visible from the surrounding declarations:

- Every row has exactly five `uint64_t` limbs and uses unsigned integer literals with `u` suffixes.
- `POW10_SPLIT` row order is significant because rows are addressed by `POW10_OFFSET[idx] + block_index`, not by named keys.
- `POW10_SPLIT_2` row order is significant because rows are addressed by `POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
- `POW10_SPLIT` row 35331 begins just before the final `POW10_OFFSET` bucket. The last value in `POW10_OFFSET` is 35346, so this chunk includes the last 15 rows before that bucket and all rows from the final bucket through table end.
- `POW10_SPLIT_2` rows 0-2136 cover all offset windows whose starts are below or equal to this range. From the visible `POW10_OFFSET_2` values, this chunk fully covers buckets starting at 0 through 2056 only up to row 2136; the next bucket starts at 2264, so the bucket that starts at 2056 continues into the next chunk.

## Dependencies

Direct dependencies for the declarations are established above this range:

- `hdr/stdint_proxy.h` provides fixed-width integer types such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` provides `size_t`.
- `TABLE_SHIFT_CONST`, `IDX_SIZE`, and `MID_INT_SIZE` define the table-mode shape expected by consumers.
- `POW10_OFFSET`, `POW10_OFFSET_2`, and `MIN_BLOCK_2` define how callers map exponent/block pairs into these flat tables.

External consumers visible in this repository:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes `ryu_long_double_constants.h`.
- `float_to_string.h` reads `POW10_SPLIT` in table mode for positive decimal blocks.
- `float_to_string.h` reads `POW10_SPLIT_2` in table mode for negative decimal blocks and lowest-block detection.
- `sources/llvm-project/libc/src/__support/CMakeLists.txt` lists this header as part of the support target.

## Risks

- Off-by-one mistakes in table generation are high impact. A single inserted, removed, or reordered row shifts every later lookup and can silently corrupt long-double decimal formatting.
- The chunk boundary splits `POW10_SPLIT_2` in the middle of its initializer and in the middle of an offset bucket. Review of this chunk alone cannot prove the `POW10_OFFSET_2` exclusive upper bounds remain valid.
- Because the arrays use deduced lengths, compile-time type checking verifies the five-limb row shape but does not independently verify that `POW10_OFFSET`, `POW10_OFFSET_2`, or `MIN_BLOCK_2` agree with generated row counts.
- The constants are large generated numeric data. Manual edits are difficult to audit semantically and should be treated as generated artifact changes requiring upstream generator or conversion-test validation.
- These constants are only used in table mode. Alternate compile-time modes such as dyadic-float or integer-calculation paths can bypass these rows, so tests must exercise the table-backed long-double path to validate them.

## Unresolved Cross-Chunk References

- The start of `POW10_SPLIT`, its declaration, and rows 0-35330 are outside this chunk.
- The top-level constants and offset tables (`TABLE_SHIFT_CONST`, `IDX_SIZE`, `POW10_OFFSET`, `POW10_OFFSET_2`, `MIN_BLOCK_2`) are outside this chunk but define how every row here is addressed.
- The remainder of `POW10_SPLIT_2`, including rows 2137-84514, its closing brace, and the file's include-guard terminator, are outside this chunk.
- The exact numeric generation method for these constants is not visible in this chunk.
- Correctness depends on `float_to_string.h` lookup formulas and `internal::mul_shift_mod_1e9(...)`, both outside this source range.
