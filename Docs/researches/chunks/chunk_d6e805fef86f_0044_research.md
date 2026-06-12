# Chunk Research: chunk_d6e805fef86f_0044

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 108901-111412

## Scope

This chunk is a contiguous slice of the generated `POW10_SPLIT_2` lookup table used by LLVM libc's long-double Ryu/float-to-string support. It contains only table initializer rows, each shaped as five unsigned 64-bit integer literals:

```cpp
{word0u, word1u, word2u, word3u, word4u},
```

The requested range has 2,512 rows and no declarations, comments, functions, macros, conditionals, or closing braces. The rows are syntactically part of `constexpr uint64_t POW10_SPLIT_2[][5]`, whose declaration begins earlier in the same file at line 35960. Counting from the start of `POW10_SPLIT_2`, this chunk covers approximately zero-based rows 72941 through 75452.

## APIs And Data Defined

- No new API is introduced inside this line range; the API is the surrounding `constexpr` table symbol `POW10_SPLIT_2`.
- Each row contributes one 5-limb table entry to `POW10_SPLIT_2`. The element type is `uint64_t[5]`, but values are written with the `u` suffix and rely on contextual conversion to `uint64_t`.
- The first four limbs are mostly full-width 64-bit chunks. The fifth limb is a smaller high limb, generally in the low millions, representing the top bits of a wider precomputed integer.
- The chunk starts immediately after prior `POW10_SPLIT_2` data with:
  `{11910863576223847402u, 14743553843649626151u, 10683780180120190118u, 10264042383400687155u, 1138502u},`
- The chunk ends with:
  `{6255318253180128735u, 14152017936535487722u, 1269713439857116696u, 7381642614193274931u, 3598422u},`
- All 2,512 visible lines match the expected five-limb initializer format.

## Control Flow

There is no control flow in this chunk. Runtime behavior appears only in consumers that index the table.

In table mode, `sources/llvm-project/libc/src/__support/float_to_string.h` uses `POW10_SPLIT_2` for negative-exponent decimal block extraction. The visible consuming flow is:

1. Compute `idx = -exponent / IDX_SIZE` for a negative binary exponent.
2. Reject requested decimal blocks before `MIN_BLOCK_2[idx]`.
3. Compute `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
4. Treat `p >= POW10_OFFSET_2[idx + 1]` as a zero block.
5. Load `val = POW10_SPLIT_2[p]`.
6. Use `val` with `mul_shift_mod_1e9(mantissa, val, shift_amount)` to produce a 9-digit decimal block.

This chunk therefore participates in control flow indirectly: if a computed `p` lands in the row interval covered here, these constants determine the multiplication/shifting result and final decimal digits.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- It contributes compile-time storage for `POW10_SPLIT_2`, a large constant table embedded in the binary when long-double table mode is enabled.
- Consumer state affected by these rows includes decimal block values generated during long-double formatting for negative exponents.
- The table rows are position-sensitive. The numeric value of each row matters, but so does its exact ordinal position relative to `POW10_OFFSET_2` and `MIN_BLOCK_2`.
- Adjacent chunks before and after this range are part of the same aggregate initializer, so this chunk is not valid C++ as a standalone fragment.

## Dependencies

- Local header dependencies visible at the top of the file are `hdr/stdint_proxy.h` for fixed-width integer types and `<stddef.h>` for `size_t`.
- The declaration depends on earlier constants in the same file:
  - `TABLE_SHIFT_CONST = 120`
  - `IDX_SIZE = 128`
  - `POW10_OFFSET_2[130]`
  - `MIN_BLOCK_2[130]`
- Consumers in `float_to_string.h` depend on this table when neither dyadic-float calculation nor integer-calculation mode is selected for the relevant path.
- `POW10_SPLIT_2` is coupled to `POW10_OFFSET_2` and `MIN_BLOCK_2`; those arrays define which row range belongs to each coarse exponent bucket and which decimal blocks are implicitly zero.
- The arithmetic consumer also depends on `UInt<MID_INT_SIZE>`, `BlockInt`, `mul_shift_mod_1e9`, `FRACTION_LEN`, `BLOCK_SIZE`, and the long-double type configuration macros in `float_to_string.h`.

## Risks And Invariants

- The core invariant is exact generated-table fidelity. A single changed limb can produce incorrect decimal output for long-double values whose lookup index selects that row.
- Row order is as important as row content. Inserting, deleting, sorting, or deduplicating rows would desynchronize `POW10_OFFSET_2` indices and corrupt many later lookups.
- The chunk boundary is arbitrary and falls in the middle of the `POW10_SPLIT_2` initializer. Validators must not expect a declaration, opening brace, closing brace, or semicolon in this range.
- The table is large and repetitive, making manual review error-prone. Mechanical checks should verify row count, five-limb shape, and consistency with generated upstream data rather than only syntax.
- Although the fifth limb appears small in this chunk, it is still a `uint64_t` table element. Narrowing assumptions in external tooling would be unsafe.
- The constants are used for formatting precision-sensitive numeric output. Failures may appear only for specific long-double exponent/block combinations, so broad randomized or exhaustive conversion tests are better than spot checks.
- This header is likely generated; hand edits risk divergence from the generator and from the related offset/min-block metadata.

## Unresolved Cross-Chunk References

- The start of `POW10_SPLIT_2`, its declaration, and earlier rows are outside this chunk.
- Later `POW10_SPLIT_2` rows and the closing `};`/include guard are outside this chunk.
- The exact exponent buckets that map into this row interval require correlating `POW10_OFFSET_2` and `MIN_BLOCK_2` from earlier lines with consumer-provided `block_index` values.
- The build-time configuration deciding whether table mode is used is outside this chunk, primarily in `float_to_string.h` and libc compile options such as `LIBC_COPT_FLOAT_TO_STR_USE_DYADIC_FLOAT`, `LIBC_COPT_FLOAT_TO_STR_USE_INT_CALC`, and `LIBC_COPT_FLOAT_TO_STR_USE_MEGA_LONG_DOUBLE_TABLE`.
- The generator or authoritative source for these constants is not present in this range, so the mathematical derivation of each row is external to the chunk.
