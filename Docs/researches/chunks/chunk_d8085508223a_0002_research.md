# Chunk Research: chunk_d8085508223a_0002

Source path: `sources/llvm-project/libc/src/__support/ryu_constants.h`
Line range: 4355-4404

## Scope

This chunk is the final slice of `ryu_constants.h`. It contains the tail of the `constexpr uint64_t POW10_SPLIT_2[3133][3]` lookup table, followed by the table terminator and the file's closing include-guard `#endif`.

The visible data rows are table entries 3086 through 3132, assuming the first initializer at line 1269 is index 0. Each row is a three-limb unsigned integer literal used by LLVM libc's Ryu-based floating-point-to-decimal formatting path.

## APIs And Data Defined

- Continues the public header-level constant `POW10_SPLIT_2`, declared earlier as `constexpr uint64_t POW10_SPLIT_2[3133][3]`.
- Provides 47 final table rows. Most rows have nonzero low, middle, and high limbs; the final nine rows progressively have a zero low limb, and the last two rows are `{0u, 0u, ...}`.
- Closes the `POW10_SPLIT_2` initializer at line 4402.
- Closes the include guard `LLVM_LIBC_SRC___SUPPORT_RYU_CONSTANTS_H` at line 4404.

The constants are part of the header API because `float_to_string.h` includes this file directly and indexes `POW10_SPLIT_2` when table-based conversion is enabled.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect:

1. `float_to_string.h` computes a negative-exponent bucket index as `idx = -exponent / IDX_SIZE`.
2. It computes a table position with `POW10_OFFSET_2[idx] + block_index - MIN_BLOCK_2[idx]`.
3. It bounds-checks that position against `POW10_OFFSET_2[idx + 1]`.
4. If still in range, it loads `POW10_SPLIT_2[p]` and feeds the three-limb value into `internal::mul_shift_mod_1e9`.

For exponents whose offset window reaches the end of `POW10_SPLIT_2`, this chunk supplies the final valid lookup values and therefore participates in the boundary behavior just before `p >= POW10_OFFSET_2[idx + 1]` becomes true.

## State And Data Effects

This chunk defines immutable `constexpr` data only. It has no mutable state, allocation, I/O, synchronization, or side effects.

The state it influences is the transient decimal digit generation state in consumers. A loaded table row becomes a fixed-point multiplier used to extract a base-1e9 digit block from a floating-point mantissa for negative binary exponents.

## Dependencies

- Requires `uint64_t` from `hdr/stdint_proxy.h`, included near the top of the header.
- Depends on constants declared earlier in the same file: `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.
- Consumed by `sources/llvm-project/libc/src/__support/float_to_string.h`, which includes `src/__support/ryu_constants.h`.
- The table-mode path is bypassed when compile-time options select dyadic-float or integer-calculation table generation instead of the precomputed tables.

## Risks And Invariants

- Exact row order is critical. Consumers index this table numerically; reordering or removing a row silently changes decimal conversion results.
- The declared extent `POW10_SPLIT_2[3133][3]` must match the number of initializer rows and the sentinel-like final offset `POW10_OFFSET_2[68] == 3133`.
- The final rows are boundary-sensitive because `float_to_string.h` compares against `POW10_OFFSET_2[idx + 1]`; an off-by-one in offsets or table length can either read past the table or incorrectly return zero digits.
- All literals use the `u` suffix and are stored in `uint64_t` limbs. The high limb values are small enough for 64 bits, but they are semantically part of a 192-bit fixed-point value; narrowing, type changes, or signed interpretation would be incorrect.
- The include guard closure belongs to the whole header. Adding content after line 4404 would place it outside the guard unless the guard is also changed.

## Unresolved Cross-Chunk References

- The declaration of `POW10_SPLIT_2`, its first 3086 entries, and the associated offsets/min-block arrays are outside this chunk.
- The generation source or proof for these Ryu constants is not visible here; numeric correctness must be established against the broader generated table or upstream algorithm.
- The precise exponent and block ranges that reach entries 3086-3132 require cross-referencing earlier `POW10_OFFSET_2` and `MIN_BLOCK_2` values with `float_to_string.h`'s caller behavior.
- Positive-exponent table data, long-double variants, and alternative no-table calculation paths are outside this chunk.
