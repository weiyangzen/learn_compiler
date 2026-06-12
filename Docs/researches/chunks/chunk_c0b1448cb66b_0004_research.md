# Chunk Research: chunk_c0b1448cb66b_0004

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 7730-10254

## Scope

This chunk is a contiguous data-only segment of the generated `constexpr uint64_t POW10_SPLIT[][5]` table used by LLVM libc's Ryu-style long double formatting support. The local range contains 2,525 initializer rows, each with five unsigned integer limbs:

```cpp
{limb0, limb1, limb2, limb3, limb4},
```

The chunk starts at line 7730 with table row index 7670, using zero-based indexing from the first `POW10_SPLIT` row at line 60. It ends at line 10254 with row index 10194. The `POW10_SPLIT` declaration begins earlier at line 59 and continues far beyond this chunk, ending just before `POW10_SPLIT_2` near line 35960.

## APIs And Data Surface

- No functions, classes, macros, templates, or public callable APIs are declared in this line range.
- The chunk contributes rows to the file-scope `constexpr uint64_t POW10_SPLIT[][5]` array declared earlier in the same file.
- Each row is a `MID_INT_SIZE / 64` limb representation. In this long-double constants header, `MID_INT_SIZE` is `256 + 64`, so each table entry has five 64-bit words.
- The table is consumed as `UInt<MID_INT_SIZE>` data by `sources/llvm-project/libc/src/__support/float_to_string.h` when table mode is active, specifically through `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index];` in the positive-exponent block path.
- The row ordering is part of the API contract even though individual rows are unnamed. Callers do not address rows in this chunk directly by source line; they reach them through offsets computed from `POW10_OFFSET[idx] + block_index`.

## Control Flow

There is no executable control flow inside this chunk. Runtime control flow appears in the consumer:

- `FloatToString::get_positive_block` computes a coarse exponent bucket `idx`, then a decimal `block_index`.
- In table mode, it selects one `POW10_SPLIT` row by adding `POW10_OFFSET[idx]` and `block_index`.
- The selected five-limb value is multiplied with the floating mantissa via `internal::mul_shift_mod_1e9`.
- The result is one base-1e9 decimal block used for formatted output.

This chunk therefore affects control flow only indirectly: if any row is wrong, the downstream lookup still succeeds but produces incorrect decimal digits for the exponent/block combinations mapped to this slice.

## State And Invariants

- State is compile-time immutable: the rows are `constexpr` table data with no mutation path.
- Every line in the requested range matches the five-limb initializer shape for `uint64_t[5]`.
- The chunk has no closing brace, declaration boundary, or table transition; it is strictly a middle slice of `POW10_SPLIT`.
- The first four limbs are full 64-bit windows. The fifth limb is also stored as `uint64_t` but, in this table segment, appears as a smaller high word of the 320-bit intermediate representation.
- The values use decimal unsigned literals with a `u` suffix. Larger values rely on normal C++ unsigned literal type selection before conversion to `uint64_t`.
- The local row count and order must remain exactly aligned with `POW10_OFFSET`; inserting, removing, or reordering any row would corrupt all later table-mode positive-block lookups.

## Dependencies

Direct declarations outside this chunk:

- `hdr/stdint_proxy.h` and `<stddef.h>` provide fixed-width integer and size types.
- `TABLE_SHIFT_CONST = 120` controls the shift used with table rows in table mode.
- `IDX_SIZE = 128` controls the exponent bucket size used to select offset ranges.
- `MID_INT_SIZE = 320` fixes the five-limb width of this table.
- `POW10_OFFSET[]` maps positive exponent buckets to starting row offsets in `POW10_SPLIT`.

Generation and maintenance dependency:

- `sources/llvm-project/libc/utils/mathtools/ryu_tablegen.py` contains the generator logic for `POW10_SPLIT` and prints `MID_INT_SIZE // 64` limbs per row. This chunk should be treated as generated numeric data rather than hand-authored logic.

Runtime consumers visible from this chunk's context:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header and uses `POW10_SPLIT` for table-mode positive decimal block extraction.
- Alternate build modes can bypass this table through dyadic-float or integer-calculation paths, but default table-mode correctness depends on these constants.

## Risks

- Silent formatting corruption: a single wrong limb compiles cleanly but can produce incorrect long double decimal output for a narrow set of exponent and block indexes.
- Index drift: because this is a middle slice of a larger positional table, any row insertion/deletion changes the meaning of all subsequent rows relative to `POW10_OFFSET`.
- Review difficulty: the data has no local semantic labels, so correctness cannot be inferred from the chunk alone. It must be validated against the generator or independent conversion tests.
- Large-header cost: the table is a huge `constexpr` object in a header. Any change can increase compile-time churn or object data differences in all translation units that include long-double formatting support.
- Literal portability sensitivity: the decimal constants are intended to fit `uint64_t`; malformed suffixes, accidental signed literals, or values above `UINT64_MAX` would become compile-time portability hazards.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT`, table constants, header guard, and includes are outside this chunk at the top of the file.
- The preceding rows before line 7730 determine the absolute offset alignment for this chunk's first row.
- Rows after line 10254 continue the same `POW10_SPLIT` table through its closing brace near line 35959; this chunk cannot establish total table length.
- `POW10_OFFSET` entries outside this chunk determine which exponent buckets and positive decimal block indexes map into rows 7670-10194.
- `float_to_string.h` defines the consumer logic and its build-mode switches; this chunk alone does not show whether a given build uses table mode or generated-on-demand alternatives.
- The generator script documents the intended mathematical construction, but this chunk does not include generator inputs, checksums, or comments tying individual rows back to exponent/block pairs.
