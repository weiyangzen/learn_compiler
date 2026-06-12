# Chunk Research: chunk_ab172d8a7734_0002

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 2652-5196

## Scope

This chunk is a middle slice of the generated long-double Ryu constants header. It contains data rows only: no declarations, functions, classes, macros, conditionals, or include-guard boundaries start or end inside the requested range.

The visible rows belong to `constexpr uint64_t POW10_SPLIT[][5]`, declared at line 59. The chunk covers 2,545 consecutive initializer rows, corresponding to table row indexes 2592 through 5136 inclusive when counting from the first row at line 60. Each row is a five-limb `uint64_t` constant used by LLVM libc's floating-point to decimal conversion code.

## APIs And Data Defined

The chunk contributes part of the public constant-data surface exported by this header:

- `POW10_SPLIT[][5]`: a compile-time table of split power-of-10 related values used in the table-driven positive-exponent path of Ryu-style formatting for wide floating-point types.
- Each visible initializer has the shape `{limb0, limb1, limb2, limb3, limb4}` and all numeric literals carry a `u` suffix. The array element type is `uint64_t`, so these literals are converted to 64-bit unsigned limbs at compile time.
- The rows are contiguous with preceding and following rows of the same table. The chunk starts at row index 2592 and ends at row index 5136; it does not include the table declaration, opening brace, closing brace, or the later `POW10_SPLIT_2` declaration.

No named API is introduced by this range alone. Consumers address these constants through the enclosing `POW10_SPLIT` symbol and offsets supplied by `POW10_OFFSET`.

## Control Flow

There is no local control flow in this chunk. Runtime behavior appears in consumers that index the table.

The visible consumer path in `sources/llvm-project/libc/src/__support/float_to_string.h` is `FloatToString<T>::get_positive_block`:

1. The constructor stores the explicit floating-point exponent and mantissa, then subtracts the fraction length from the exponent.
2. `get_positive_block(block_index)` handles values with `exponent >= -FRACTION_LEN`.
3. It computes `idx` as zero for negative exponents, otherwise as `ceil(exponent / IDX_SIZE)`, with `IDX_SIZE == 128`.
4. In table mode, it selects `SHIFT_CONST == TABLE_SHIFT_CONST` and loads `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
5. It computes `shift_amount = SHIFT_CONST + idx * IDX_SIZE - exponent`.
6. It passes the mantissa, selected five-limb table value, and shift amount to `internal::mul_shift_mod_1e9` to produce one 9-digit block.

This chunk therefore participates only when `POW10_OFFSET[idx] + block_index` falls between 2592 and 5136. The line range itself does not show which exponent or block-index combinations land in this interval; that requires the offset table and caller state from other chunks.

## State And Data Effects

The chunk defines immutable compile-time data. It performs no reads, writes, allocation, locking, branching, or mutation.

At runtime, these rows indirectly affect decimal formatting output. A selected row becomes the multiplicative/scaling constant used to extract a base-1e9 digit block from the mantissa. Incorrect data in one row would not corrupt local memory by itself, but it could produce wrong decimal digits for the subset of long-double values whose `idx` and `block_index` select that row.

Important state assumptions visible around this chunk:

- `TABLE_SHIFT_CONST` is 120, so table entries are generated to match a 120-bit table shift in the consumer calculation.
- `MID_INT_SIZE` is 320, matching five 64-bit limbs.
- `POW10_OFFSET` maps the coarse exponent bucket `idx` into a contiguous section of `POW10_SPLIT`.
- `IDX_SIZE` is 128, so each coarse bucket spans 128 binary exponent positions.

## Dependencies

- `hdr/stdint_proxy.h` supplies fixed-width integer types such as `uint64_t`.
- `<stddef.h>` supplies `size_t` for constants declared earlier in the header.
- The surrounding header defines `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET`, `POW10_OFFSET_2`, `MIN_BLOCK_2`, `POW10_SPLIT`, and `POW10_SPLIT_2`.
- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header and indexes `POW10_SPLIT` in table mode for positive-block conversion.
- The table-driven consumer depends on helper code in `float_to_string.h` and its included support headers, especially `internal::mul_shift_mod_1e9`, `internal::length_for_num`, `FPBits`, and the `UInt<MID_INT_SIZE>` arithmetic type.
- Build selection macros affect whether this table is used. `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, or no-table style configurations can route conversion through calculated constants instead of `POW10_SPLIT`.

## Risks And Invariants

- Numeric fidelity is the primary invariant. The file is generated-style constant data; a one-digit change in a limb can silently produce incorrect formatted output for a narrow exponent/block region.
- Row ordering is part of the API. `POW10_OFFSET[idx] + block_index` assumes that each row is in its generated position. Inserting, deleting, or reordering rows in this chunk would shift all subsequent lookups.
- Chunk boundaries are not semantic boundaries. The first visible row continues a table section that started at line 59, and the last visible row is followed immediately by more rows from the same table.
- The table shape must remain five `uint64_t` limbs per row because consumers assign entries into `UInt<MID_INT_SIZE>` and use 320-bit arithmetic.
- `POW10_OFFSET` bounds must stay synchronized with the actual `POW10_SPLIT` length. This chunk cannot prove the offset values are correct for all rows.
- Formatting correctness depends on matching `TABLE_SHIFT_CONST`, table generation parameters, `IDX_SIZE`, and the arithmetic in `mul_shift_mod_1e9`. Changing any one independently risks off-by-one digit extraction, bad rounding-adjacent behavior, or missing nonzero digit blocks.
- Literal suffix and type assumptions matter for portability. The rows rely on unsigned integer constants that fit conversion to `uint64_t`; replacing them with signed or narrower expressions could introduce compile-time diagnostics or different values on unusual targets.

## Unresolved Cross-Chunk References

- Lines 1-58 contain the include guard, includes, scalar constants, `POW10_OFFSET`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`; those are needed to interpret how this table slice is indexed.
- Lines 59-2651 contain the `POW10_SPLIT` declaration and earlier rows, including row indexes 0 through 2591.
- Lines 5197-35958 contain the remaining `POW10_SPLIT` rows and the closing brace for the table.
- Lines 35960-120476 define `POW10_SPLIT_2`, the separate table used for negative-block conversion.
- `float_to_string.h` contains the runtime conversion logic, feature-macro alternatives, and bounds behavior for table indexes; the constants chunk alone cannot show all values that select these rows.
- The external generator or source specification for the Ryu long-double tables is not visible in this chunk, so the mathematical derivation of each five-limb row remains cross-file or external knowledge.
