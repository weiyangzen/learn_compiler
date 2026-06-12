# Chunk Research: chunk_2cba0a9da9d4_0009

Source: `sources/llvm-project/libc/src/__support/ryu_long_double_constants.h`  
Line range: 20328-22840

## Scope

This chunk is a middle slice of the `constexpr uint64_t POW10_SPLIT[][5]` initializer in `ryu_long_double_constants.h`. The enclosing header provides precomputed Ryu conversion constants for LLVM libc long-double formatting. The chunk contains 2,513 consecutive table rows, each written as a five-limb unsigned initializer:

```c++
{limb0, limb1, limb2, limb3, limb4},
```

There are no function definitions, branches, macros, type declarations, comments, or named APIs inside the requested line range itself. Its behavior is entirely data-driven through consumers of the enclosing `POW10_SPLIT` table.

## APIs And Data Shape

- Visible exported object fragment: `POW10_SPLIT[][5]`, declared earlier in the same file as a `constexpr uint64_t` two-dimensional array.
- Each row maps to a `UInt<MID_INT_SIZE>` value when consumed by table-mode float-to-string code. In this long-double constants header, `MID_INT_SIZE` is `(256 + 64)`, so five 64-bit limbs match the 320-bit storage width.
- Values use unsigned integer suffixes (`u`). Although many entries exceed 32 bits, C++ literal typing promotes them to a wide enough unsigned type before initialization into `uint64_t`.
- The requested lines are not aligned with the full array declaration or terminator. The chunk starts immediately after another valid row and ends immediately before another valid row, so it is only meaningful as part of the surrounding initializer.

## Control Flow

This chunk has no local control flow. Runtime control flow is external:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header for long-double table mode.
- In positive exponent/block handling, `get_positive_block` computes an index `idx`, then loads `val = POW10_SPLIT[POW10_OFFSET[idx] + block_index]`.
- The loaded five-limb value is later passed to `internal::mul_shift_mod_1e9` with the mantissa and a shift derived from `TABLE_SHIFT_CONST`, `idx * IDX_SIZE`, and the binary exponent.

For this specific slice, the visible `POW10_OFFSET` boundaries show it covers parts of multiple positive-table coarse sections. The range begins inside the section around offsets `19933..20348`, includes all rows for offsets `20348..22489`, and ends inside the section `22489..22930`. Cross-chunk consumers depend on adjacent chunks for the beginning and end of those sections.

## State And Invariants

- The data is compile-time immutable (`constexpr`) and has no mutable state.
- Row order is semantically significant. Offsets in `POW10_OFFSET` address rows by absolute position in the full `POW10_SPLIT` table; sorting, deduplicating, inserting, or deleting rows would corrupt conversions.
- Each row must retain exactly five limbs to preserve aggregate initialization compatibility with `UInt<320>`/`uint64_t[5]` usage.
- Several rows contain zero high limbs, for example transitions where later limbs become `0u`. These are likely intentional representations of smaller big integers within the fixed five-limb width, not padding that can be removed.
- The fifth limb is frequently much smaller than full 64-bit range, but it remains part of the same fixed-width representation.

## Dependencies

Direct dependencies visible from the enclosing file:

- `hdr/stdint_proxy.h` supplies fixed-width integer aliases such as `uint32_t`, `uint64_t`, and `uint16_t`.
- `<stddef.h>` supplies `size_t`.
- Constants declared before this table include `TABLE_SHIFT_CONST`, `IDX_SIZE`, `MID_INT_SIZE`, `POW10_OFFSET`, `POW10_OFFSET_2`, and `MIN_BLOCK_2`.

External consumer dependencies visible from repository search:

- `sources/llvm-project/libc/src/__support/float_to_string.h` includes this header.
- `float_to_string.h` table mode uses `POW10_SPLIT` for positive blocks and `POW10_SPLIT_2` plus `POW10_OFFSET_2`/`MIN_BLOCK_2` for negative blocks.
- Compile-time configuration macros can select dyadic-float or integer-calculation modes instead of table mode, but the constants remain the table-mode data source.

## Risks

- Data corruption risk is high: any single changed literal may produce subtly incorrect decimal digits for a narrow long-double exponent/block combination.
- Boundary risk is high because the chunk starts and ends mid-array and mid-offset-region. Validation must merge with adjacent chunks before reasoning about complete `POW10_OFFSET` sections.
- Reviewability risk is high because this is generated numeric data with little local semantic signal; correctness should be checked against the generator or upstream LLVM source, not by manual inspection.
- ABI/API risk is low inside this chunk because it adds no names and changes no type signatures.
- Build risk exists if any row loses a comma, brace, suffix, or limb, because the surrounding aggregate initializer depends on strict syntax continuity.

## Unresolved Cross-Chunk References

- The opening declaration of `POW10_SPLIT`, header constants, include guard, and earlier rows are outside this chunk.
- The closing rows of `POW10_SPLIT` and transition to `POW10_SPLIT_2` occur after this chunk.
- Full validation requires checking `POW10_OFFSET` values against complete row counts across all chunks. This slice alone cannot prove that every offset maps to a valid row.
- The generation method for these constants is not visible in this chunk. A merged report should identify the upstream/generated source of the Ryu long-double tables if available.
- Consumer behavior in `float_to_string.h` is only referenced by repository search and nearby context, not defined in this source chunk.
