# Chunk Research: chunk_f23e4043272b_0006

Source path: `sources/rust/library/stdarch/crates/core_arch/src/aarch64/neon/generated.rs`  
Line range: 31261-31526

## Scope Summary

This chunk is part of the generated AArch64 NEON intrinsic wrapper surface in Rust `core_arch`. It covers a consecutive group of `vzip2*` functions that expose Arm NEON "zip second half" operations for unsigned integer and polynomial vector types. Each API has separate little-endian and big-endian definitions selected by `#[cfg(target_endian = ...)]`.

The requested range begins at lines 31261-31262 with only the closing braces of the preceding `vzip2q_u16` big-endian implementation, whose declaration and body start before this chunk. The complete APIs in this chunk run from `vzip2_u32` through `vzip2q_p64`.

## APIs and Symbols

Visible complete public functions:

- `pub fn vzip2_u32(a: uint32x2_t, b: uint32x2_t) -> uint32x2_t`, with little-endian implementation at lines 31263-31275 and big-endian implementation at lines 31276-31293.
- `pub fn vzip2q_u32(a: uint32x4_t, b: uint32x4_t) -> uint32x4_t`, with little-endian implementation at lines 31294-31306 and big-endian implementation at lines 31307-31324.
- `pub fn vzip2q_u64(a: uint64x2_t, b: uint64x2_t) -> uint64x2_t`, with little-endian implementation at lines 31325-31337 and big-endian implementation at lines 31338-31355.
- `pub fn vzip2_p8(a: poly8x8_t, b: poly8x8_t) -> poly8x8_t`, with little-endian implementation at lines 31356-31368 and big-endian implementation at lines 31369-31386.
- `pub fn vzip2q_p8(a: poly8x16_t, b: poly8x16_t) -> poly8x16_t`, with little-endian implementation at lines 31387-31405 and big-endian implementation at lines 31406-31433.
- `pub fn vzip2_p16(a: poly16x4_t, b: poly16x4_t) -> poly16x4_t`, with little-endian implementation at lines 31434-31446 and big-endian implementation at lines 31447-31464.
- `pub fn vzip2q_p16(a: poly16x8_t, b: poly16x8_t) -> poly16x8_t`, with little-endian implementation at lines 31465-31477 and big-endian implementation at lines 31478-31495.
- `pub fn vzip2q_p64(a: poly64x2_t, b: poly64x2_t) -> poly64x2_t`, with little-endian implementation at lines 31496-31508 and big-endian implementation at lines 31509-31526.

Every complete function in the chunk has:

- `#[doc = "Zip vectors"]`.
- An Arm documentation link matching the function name.
- `#[inline]`.
- `#[target_feature(enable = "neon")]`.
- `#[stable(feature = "neon_intrinsics", since = "1.59.0")]`.
- `#[cfg_attr(all(test, not(target_env = "msvc"), target_endian = "little"), assert_instr(zip2))]`.

## Control Flow and Behavior

There is no data-dependent branching. The only control selection is compile-time conditional compilation:

- Little-endian targets compile the direct `simd_shuffle!` versions.
- Big-endian targets compile wrappers that reverse lane order before and after applying the same logical zip shuffle.
- The `assert_instr(zip2)` test attribute is gated to little-endian non-MSVC test builds, even on big-endian function definitions; because those definitions are not compiled on little-endian targets, this assertion effectively applies to the little-endian functions only.

The little-endian implementations select the second zipped half from concatenated vectors `a` and `b` using constant lane-index arrays:

- 2-lane 32-bit and 64-bit result forms use `[1, 3]`, producing the odd/high lane from `a` followed by the corresponding lane from `b`.
- 4-lane 32-bit and 16-bit polynomial forms use `[2, 6, 3, 7]` or equivalent lane counts, selecting the upper half of each input and interleaving by lane.
- 8-lane 8-bit and 16-bit result forms use `[4, 12, 5, 13, 6, 14, 7, 15]`.
- 16-lane 8-bit result form uses `[8, 24, 9, 25, 10, 26, 11, 27, 12, 28, 13, 29, 14, 30, 15, 31]`.

The big-endian implementations all follow the same pattern:

1. Reverse the lane order of input `a` with `simd_shuffle!(a, a, reverse_indices)`.
2. Reverse the lane order of input `b` with the same index list.
3. Compute `ret_val` using the little-endian logical `vzip2` shuffle indices.
4. Reverse `ret_val` back with the same lane-order reverse index list.

This compensates for lane ordering differences so the Rust API has the same semantic lane result across endianness.

## State and Data

The chunk contains only pure SIMD wrapper functions:

- No mutable globals.
- No local mutable state.
- No allocation, I/O, synchronization, panics, or error paths.
- The only locals are big-endian temporary bindings named `a`, `b`, and `ret_val`, each holding intermediate vector values.

The `unsafe` blocks are required to invoke `simd_shuffle!`; they do not expose caller-visible unsafe APIs because the functions themselves are safe `pub fn`s guarded by target-feature requirements.

## Dependencies

Visible dependencies and contracts include:

- AArch64 NEON support via `#[target_feature(enable = "neon")]`.
- Rust SIMD vector aliases: `uint32x2_t`, `uint32x4_t`, `uint64x2_t`, `poly8x8_t`, `poly8x16_t`, `poly16x4_t`, `poly16x8_t`, and `poly64x2_t`. Their definitions are outside this chunk.
- The compiler-provided or core-arch-provided `simd_shuffle!` macro, which must accept the vector operands and constant lane index arrays used here.
- The `assert_instr(zip2)` test helper/macro, defined elsewhere in the stdarch test infrastructure, used to verify expected instruction lowering.
- Stability and documentation attributes that bind these functions to the `neon_intrinsics` stable API since Rust 1.59.0.
- The generated-file convention in the surrounding file: identical function names are legal because exactly one endian-specific definition is compiled for a given target.

## Risks and Edge Cases

- Lane-index correctness is the main behavioral risk. These functions are tiny wrappers, so an incorrect constant index list would silently produce the wrong NEON lane ordering while still type-checking.
- The big-endian reversal pattern is easy to break if regenerated inconsistently. It depends on reversing both inputs, applying the little-endian shuffle, and reversing the result with the correct lane count for each vector type.
- Test coverage is asymmetric in this visible code: `assert_instr(zip2)` is only configured for little-endian non-MSVC test builds. Big-endian behavior relies on the generated shuffle sequence and any broader tests elsewhere.
- The duplicate public function names depend on mutually exclusive `#[cfg(target_endian = "little")]` and `#[cfg(target_endian = "big")]`. If copied without those guards, these definitions would collide.
- The APIs require the NEON target feature. Callers outside a context where NEON is available must respect Rust's target-feature calling rules.
- This chunk starts mid-function at lines 31261-31262, so a parser or reviewer considering only this chunk will see unmatched closing braces unless the previous chunk is included.

## Unresolved Cross-Chunk References

- The preceding `vzip2q_u16` big-endian implementation starts before line 31261; this chunk only includes its final two closing braces.
- The type aliases for all vector types are defined outside this line range.
- The definition and exact safety contract of `simd_shuffle!` are outside this chunk.
- The `assert_instr` macro/helper and test harness behavior are outside this chunk.
- Adjacent chunks are needed to place these wrappers in the full generated `vzip2` family, including earlier signed and unsigned variants and later functions after `vzip2q_p64`.
