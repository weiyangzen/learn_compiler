# Chunk Research: chunk_99bb6e1ea432_0002

Source: `sources/llvm-project/libcxx/src/include/ryu/d2fixed_full_table.h`
Line range: 3533-4451

## Scope

This chunk is the final portion of libc++'s Ryu fixed-format double conversion table header. Lines 3533-4444 are initializer rows inside:

```cpp
inline constexpr uint64_t __POW10_SPLIT_2[3133][3]
```

The chunk then closes the table, the `std` namespace macro, clang-format suppression, and the include guard at lines 4445-4451.

Because `__POW10_SPLIT_2` starts its first initializer row at line 1312 and has one row per line, this chunk covers table indices `2221` through `3132` inclusive. That is the tail of the table: the final 912 three-limb multipliers.

## APIs and Data Contracts

The chunk exposes no functions or classes. Its externally relevant API is compile-time data in namespace `std`, made available through inclusion of `include/ryu/d2fixed_full_table.h`.

The active data contract is:

- `__POW10_SPLIT_2` is a fixed-size `uint64_t[3133][3]` table.
- Each row is a three-limb multiplier used by Ryu's fixed/scientific double formatting path for negative binary exponents.
- Rows are addressed indirectly through `__POW10_OFFSET_2[__idx] + block - __MIN_BLOCK_2[__idx]`.
- `__POW10_OFFSET_2` ends with sentinel value `3133`, matching one past the final row closed by this chunk.
- Values are unsigned integer literals with `u` suffix. Although `u` is narrower than `uint64_t`, the large constants are accepted as the first type in the literal candidate list that can represent them, then stored in `uint64_t`.

The line range covers `__POW10_SPLIT_2` indices that overlap offset buckets:

- Tail of bucket `56`: indices `2221..2234`.
- Full buckets `57..66`: indices `2235..3045`.
- Final bucket `67`: indices `3046..3132`.

Bucket `68` in `__POW10_OFFSET_2` is the sentinel, not a data bucket.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is determined by consumers in `sources/llvm-project/libcxx/src/ryu/d2fixed.cpp`.

The fixed-format path `__d2fixed_buffered_n()` reaches `__POW10_SPLIT_2` only when decoded double exponent `__e2 < 0`. It computes:

- `__idx = -__e2 / 16`
- `__i` as a 9-digit fractional block index
- `__j = __ADDITIONAL_BITS_2 + (-__e2 - 16 * __idx)`
- `__p = __POW10_OFFSET_2[__idx] + __i - __MIN_BLOCK_2[__idx]`

If `__p` is in the bucket range, it calls:

```cpp
__mulShift_mod1e9(__m2 << 8, __POW10_SPLIT_2[__p], __j + 8)
```

The scientific-format path in the same source uses the same table for `__e2 < 0`, with a similar `__p` calculation and a bounds check against `__POW10_OFFSET_2[__idx + 1]`. The output of `__mulShift_mod1e9` is a 9-digit decimal block that later flows into digit appending and rounding logic.

## State and Invariants

The table is immutable `inline constexpr` state. It has no dynamic initialization and no mutation.

Important invariants visible from this chunk and adjacent table metadata:

- The table must contain exactly 3133 rows; this chunk supplies the final row at index `3132`.
- The closing `};` at line 4445 terminates the full `__POW10_SPLIT_2` definition.
- The final rows include many leading zero low limbs, which is expected for high-index decimal-block multipliers and must not be normalized or compacted independently.
- The final offset sentinel `__POW10_OFFSET_2[68] == 3133` depends on this chunk ending the array at exactly index `3132`.
- Formatting is intentionally under `// clang-format off`; reformatting would create noisy divergence from upstream-generated table data.

## Dependencies

This chunk depends on declarations earlier in the same file:

- `_LIBCPP_BEGIN_NAMESPACE_STD` and `_LIBCPP_END_NAMESPACE_STD` from `<__config>`.
- `__TABLE_SIZE_2`, `__ADDITIONAL_BITS_2`, `__POW10_OFFSET_2`, and `__MIN_BLOCK_2`.
- The opening declaration of `__POW10_SPLIT_2[3133][3]`.

Runtime consumers depend on:

- `d2fixed.cpp` including this header.
- `__mulShift_mod1e9()` accepting a pointer to three `uint64_t` limbs.
- Ryu helpers such as `__ryu_umul128`, `__mod1e9`, digit table appenders, and `to_chars_result` handling.

Build-system dependency is recorded in `sources/llvm-project/libcxx/src/CMakeLists.txt`, which lists this header as part of the libc++ source support files.

## Risks

The main risk is silent numeric corruption. Any changed row, omitted row, duplicated row, or shifted line in this chunk can cause incorrect decimal digits for specific negative-exponent `double` values, especially high-precision fixed/scientific formatting cases.

Specific risks:

- Off-by-one changes near line 3533 would desynchronize this chunk from the previous chunk's table rows.
- Off-by-one changes near line 4444 would break the `3133` sentinel contract.
- Editing only one limb of a row is hard to detect by syntax checks; it requires conversion tests against known-good outputs or regeneration from the Ryu table generator.
- Removing the final namespace or include-guard closure would make the header fail to compile, but changing data values would still compile.
- The data has no local semantic labels, so reviewers must rely on array index math and upstream provenance.

## Unresolved Cross-Chunk References

This chunk starts in the middle of `__POW10_SPLIT_2`; indices `0..2220` and the array declaration are in earlier chunks. The exact generation formula and provenance for these constants are not visible in this chunk.

The metadata arrays `__POW10_OFFSET_2` and `__MIN_BLOCK_2` are outside this range, but they define how the rows in this chunk are sliced by exponent bucket.

The executable rounding, zero-fill, digit appending, and buffer-capacity behavior is in `d2fixed.cpp`, outside this source chunk. This report infers table use from those consumers but does not verify every numeric row against a generator.
