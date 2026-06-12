# Chunk Research: chunk_3bca902d901a_0028

Source path: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`
Line range: 68624-71146

## Scope

This chunk is a contiguous middle slice of the `constexpr uint64_t POW10_SPLIT_2[][5]` table declared earlier in the same header at line 35960. The chunk contains 2,523 array rows, corresponding to table-relative indices 32663 through 35185 if line 35961 is treated as `POW10_SPLIT_2[0]`. Each row is a five-limb unsigned initializer:

```cpp
{ limb0, limb1, limb2, limb3, limb4 },
```

The visible span begins at line 68624 with an ordinary row already inside the table and ends at line 71146 with another ordinary row; both boundaries are mid-table and rely on neighboring chunks for syntactic completion of the array.

## APIs And Data Exposed

The source file exports compile-time constants used by LLVM libc's floating-point-to-decimal conversion path:

- `TABLE_SHIFT_CONST = 120`
- `IDX_SIZE = 128`
- `MID_INT_SIZE = 320`
- `POW10_OFFSET[]`
- `POW10_OFFSET_2[130]`
- `MIN_BLOCK_2[130]`
- `POW10_SPLIT[][5]`
- `POW10_SPLIT_2[][5]`

This chunk contributes only data rows to `POW10_SPLIT_2`. It introduces no new declarations, functions, types, macros, namespaces, or include dependencies. The row type is inherited from the table declaration: five `uint64_t` values per row.

## Control Flow

There is no local executable control flow in this chunk. Runtime behavior comes from consumers indexing into `POW10_SPLIT_2`.

The visible consumer in `sources/llvm-project/libc/src/__support/float_to_string.h` is the table-mode negative-exponent path. It computes:

- `idx = -exponent / IDX_SIZE`
- rejects blocks before `MIN_BLOCK_2[idx]`
- computes `p = POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`
- rejects `p >= POW10_OFFSET_2[idx + 1]`
- loads `val = POW10_SPLIT_2[p]`
- feeds `val` to `internal::mul_shift_mod_1e9(...)`

Thus rows in this chunk are reached only through offset-table arithmetic driven by the binary exponent and requested decimal block. This chunk itself has no branching, but any incorrect row affects the digit block produced for the corresponding `p` range.

## State And Invariants

The chunk is immutable `constexpr` data. Important invariants visible or implied by the surrounding declarations are:

- Every row must have exactly five `uint64_t` limbs to match `POW10_SPLIT_2[][5]` and `UInt<MID_INT_SIZE>` use with `MID_INT_SIZE == 320`.
- Values use `u` suffixes and must fit within unsigned 64-bit integer literal semantics.
- Row order is semantically significant because consumers index by computed offset, not by key or metadata.
- The table must remain consistent with `POW10_OFFSET_2` and `MIN_BLOCK_2`; those arrays define which `p` values are valid for each exponent bucket.
- The chunk starts and ends inside the array body, so its correctness depends on previous and following chunks preserving commas, row count, and declaration closure.

## Dependencies

Direct dependencies from the enclosing header:

- `hdr/stdint_proxy.h` supplies fixed-width integer typedefs such as `uint64_t`, `uint32_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.

Functional dependencies in consumers:

- `float_to_string.h` includes this header and uses `POW10_SPLIT_2` in table mode unless calculation-only options are selected.
- The table rows are copied into `UInt<MID_INT_SIZE>` and used by `internal::mul_shift_mod_1e9` to compute base-1e9 decimal digit blocks.
- `POW10_OFFSET_2` and `MIN_BLOCK_2` are coupled to the row positions in this table and must be researched with adjacent file chunks for full validation.

## Risks

- Data corruption risk is high: a single wrong limb can silently produce incorrect decimal output for long double values in a narrow exponent/block region.
- Off-by-one or dropped-row edits are especially dangerous because `POW10_SPLIT_2` is position-addressed by `p`; shifting later rows would mis-map many constants.
- The table is large and generated-looking, so manual review is poor at detecting transposed limbs, missing suffixes, or misplaced commas.
- Since this chunk does not include the table declaration or closing brace, syntax validity and total row count cannot be established from this chunk alone.
- Consumers rely on compile-time indexing and fixed limb width. Any row with fewer or more than five values would be a build failure; any numerically wrong but well-formed row would likely require conversion tests or generator regeneration to catch.

## Unresolved Cross-Chunk References

- The generator or mathematical source for `POW10_SPLIT_2` is not visible in this chunk. Adjacent or repository-level research should identify how these constants are produced and validated.
- The table declaration is outside the chunk at line 35960, and the table closing delimiter is outside this chunk after line 71146.
- The mapping from table-relative indices 32663-35185 to exponent buckets depends on `POW10_OFFSET_2`/`MIN_BLOCK_2`, which are declared near the top of the file and must be considered by merged file research.
- The chunk begins immediately after previous rows and continues into following rows; neighboring chunks must confirm no row duplication, omission, or boundary artifact around lines 68623/68624 and 71146/71147.
- Full behavioral coverage depends on `float_to_string.h` specializations and build flags such as table mode versus dyadic-float or integer-calculation modes, which are outside this header chunk.
