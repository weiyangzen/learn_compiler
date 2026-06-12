# Chunk Research: chunk_3a7bba7970c7_0037

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 91310-93821

## Scope

This chunk is a data-only middle slice of LLVM libc's generated long-double Ryu constants header. The requested range lies entirely inside the already-open `constexpr uint64_t POW10_SPLIT_2[][5]` initializer, which starts at line 35960.

The chunk contains 2,512 consecutive five-limb table rows and no declarations, functions, classes, templates, macros, branches, loops, comments, or namespace transitions. Counting the first `POW10_SPLIT_2` initializer at line 35961 as row 0, this range covers rows 55349 through 57860.

## APIs And Data Defined

- This chunk does not introduce a new API symbol. It contributes rows to the file-scope `POW10_SPLIT_2` constant array.
- Each entry has the fixed shape `uint64_t[5]`, matching the file-level `MID_INT_SIZE = 320`.
- Values are decimal unsigned integer literals with `u` suffixes. The first four limbs often use full 64-bit ranges; the fifth limb is usually a smaller high limb but remains part of the fixed-width representation.
- The rows are addressed positionally by `float_to_string.h`; individual entries have no names or local metadata.
- From `POW10_OFFSET_2`, this slice covers the tail of bucket 104 (`55212..56264`), all of bucket 105 (`56265..57327`), and the start of bucket 106 (`57328..58399`). The corresponding `MIN_BLOCK_2` values are 441, 445, and 450.

## Control Flow

There is no executable control flow in this chunk. Runtime control is external in `sources/llvm-project/libc/src/__support/float_to_string.h`:

1. The negative-exponent table path computes `idx = -exponent / IDX_SIZE`.
2. It returns zero when `block_index < MIN_BLOCK_2[idx]`.
3. It computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. It bounds-checks `p` against `POW10_OFFSET_2[idx + 1]`.
5. It reads `POW10_SPLIT_2[p]` and passes that five-limb value into `internal::mul_shift_mod_1e9(...)` with `TABLE_SHIFT_CONST`.

This chunk affects only conversions whose computed `p` falls in rows 55349-57860.

## State And Data Effects

- The chunk stores immutable compile-time data only.
- It performs no reads, writes, allocation, locking, I/O, or runtime initialization.
- Row order is semantic state: `POW10_OFFSET_2` and `MIN_BLOCK_2` map exponent/block pairs to absolute row positions, so the same literal values at different positions would mean different conversion inputs.
- The visible data includes normal dense five-limb rows, sparse rows with leading zero limbs near bucket transitions, and small seed-like rows with trailing zero limbs. These sparse rows are expected in generated fixed-width big-integer tables and should not be normalized or removed locally.

## Dependencies

- `hdr/stdint_proxy.h` supplies `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.
- File-level constants outside this chunk define the table contract: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header and reads `POW10_SPLIT_2` in table mode for negative long-double decimal block extraction, lowest-block detection, and zero-block calculations.
- `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` contains generator logic for the split power tables and matching offset/min-block arrays. This chunk should be treated as generated output.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong limb can compile cleanly but produce incorrect long-double decimal digits for a narrow exponent/block combination.
- Positional integrity is equally important. Inserting, deleting, or reordering any row would shift later `p` lookups and desynchronize this table from `POW10_OFFSET_2`.
- The five-limb width must remain synchronized with `MID_INT_SIZE = 320` and the consumer's `UInt<MID_INT_SIZE>` operations.
- Boundary validation is incomplete from this slice alone because it starts and ends mid-initializer and mid-offset-bucket.
- Manual review cannot prove mathematical correctness of these generated constants. Practical validation requires regeneration from the table generator or conversion tests that exercise table-mode long-double formatting.
- The table is header-resident `constexpr` data; changes can affect compile-time and object data for translation units that instantiate the table-backed path.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2`, file includes, include guard, sizing constants, and offset/min-block arrays are before this chunk.
- Rows before 55349 complete the earlier portion of bucket 104 and all preceding negative-exponent buckets.
- Rows after 57860 continue bucket 106 and the remainder of `POW10_SPLIT_2` through its final row and closing brace.
- The exact mathematical exponent/block meaning of each row requires the generator and the full offset/min-block tables, not just this slice.
- Runtime rounding, digit emission, and formatting policy are implemented in `float_to_string.h` and downstream conversion code outside this constants chunk.
