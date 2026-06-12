# Chunk Research: chunk_c9341669e644_0011

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 69464-71136

## Scope

This chunk is the final span of the generated ARM shared NEON intrinsic source. It begins inside the closing big-endian implementation of `vuzpq_u32`, then covers the remaining polynomial `vuzp` intrinsics and a broad family of `vzip`/`vzipq` intrinsics. The source file itself ends at line 71136, exactly at the close of the big-endian `vzipq_p16` implementation.

The visible functions are pure vector lane rearrangement wrappers. They expose Rust functions named after Arm C intrinsics, use conditional compilation for target endian and architecture, and implement the operation through `simd_shuffle!` plus `transmute` into NEON pair-return structs.

## APIs

### Partial API at the chunk boundary

- Lines 69464-69468 close the big-endian `vuzpq_u32(a: uint32x4_t, b: uint32x4_t) -> uint32x4x2_t` body that started before this chunk. Only its final result re-reversal and return are visible here.

### Unzip intrinsics

The fully visible unzip functions interleave by extracting even lanes into the first result vector and odd lanes into the second result vector:

- `vuzp_p8(a: poly8x8_t, b: poly8x8_t) -> poly8x8x2_t`
- `vuzpq_p8(a: poly8x16_t, b: poly8x16_t) -> poly8x16x2_t`
- `vuzp_p16(a: poly16x4_t, b: poly16x4_t) -> poly16x4x2_t`
- `vuzpq_p16(a: poly16x8_t, b: poly16x8_t) -> poly16x8x2_t`

Each has separate little-endian and big-endian definitions guarded by `#[cfg(target_endian = "...")]`. These functions require NEON and, for 32-bit Arm, also enable `v7`. On non-Arm targets in this file's supported set they are stable under `neon_intrinsics` since Rust 1.59.0; on `target_arch = "arm"` they remain under `stdarch_arm_neon_intrinsics`.

### Zip intrinsics

The visible zip functions combine alternating lanes from the two input vectors into pair-return structs:

- Half precision: `vzip_f16` and `vzipq_f16`, guarded by `#[target_feature(enable = "neon,fp16")]`, stable under `stdarch_neon_fp16` since Rust 1.94.0 on non-Arm targets, and excluded on `arm64ec`.
- 32-bit scalar-width vectors: `vzip_f32`, `vzip_s32`, and `vzip_u32`.
- 8-bit and 16-bit short vectors: `vzip_s8`, `vzip_s16`, `vzip_u8`, `vzip_u16`, `vzip_p8`, and `vzip_p16`.
- 128-bit vectors: `vzipq_f32`, `vzipq_s8`, `vzipq_s16`, `vzipq_s32`, `vzipq_u8`, `vzipq_u16`, `vzipq_u32`, `vzipq_p8`, and `vzipq_p16`.

All fully visible functions are `pub fn`, `#[inline]`, and use Arm documentation links in `#[doc]` attributes. Test-only `assert_instr` attributes encode expected instruction selection: `vuzp` or `uzp1`/`uzp2` for unzip; `vzip`, `vzip.16`, `vtrn`, or `vorr` on Arm depending on width; and `zip1`/`zip2` on AArch64/Arm64EC.

## Control Flow

The functions have no data-dependent branches or loops. Control flow is almost entirely compile-time:

- Target endian chooses one of two duplicate definitions with the same public intrinsic name and type signature.
- Target architecture attributes choose stabilization metadata, required target features, and test instruction assertions.
- `vzip_f16` and `vzipq_f16` add `#[cfg(not(target_arch = "arm64ec"))]`, so these APIs are absent for Arm64EC even though many other functions in this chunk include Arm64EC test assertions.

Within each function body, the little-endian path is a straight-line sequence:

1. Build `a0` with a constant `simd_shuffle!` mask over `a` and `b`.
2. Build `b0` with the companion constant mask.
3. Return `transmute((a0, b0))` as the relevant `...x2_t` tuple struct type.

The big-endian path wraps the same conceptual shuffle with lane-order correction:

1. Reverse lanes of each input vector with `simd_shuffle!(a, a, [...])` and `simd_shuffle!(b, b, [...])`.
2. Apply the same operation-specific lane-selection pattern used by the little-endian form.
3. `transmute` the two temporary vectors into the pair-return struct.
4. Reverse each result field, then return the adjusted struct.

The shuffle masks encode the operation width:

- 2-lane 32-bit `vzip_*32` uses `[0, 2]` and `[1, 3]`.
- 4-lane 16/32-bit results commonly use `[0, 4, 1, 5]` and `[2, 6, 3, 7]`.
- 8-lane 8/16-bit or q16 results use `[0, 8, 1, 9, 2, 10, 3, 11]` and `[4, 12, 5, 13, 6, 14, 7, 15]`.
- 16-lane q8 results use `[0, 16, 1, 17, ... 7, 23]` and `[8, 24, 9, 25, ... 15, 31]`.
- `vuzp` uses even-lane and odd-lane masks such as `[0, 2, 4, ...]` and `[1, 3, 5, ...]`.

## State and Data Ownership

There is no persistent state, heap allocation, mutation outside local temporaries, or memory ownership transfer. Each function takes fixed-size SIMD vector values by value and returns a fixed-size pair struct by value.

The only local mutation appears in big-endian implementations after `transmute`: `let mut ret_val` is used so the two tuple fields can be replaced by lane-reversed versions. This mutation is local to the return construction and has no observable aliasing.

The unsafe blocks rely on compile-time lane masks, vector type layouts, and the pair-return structs having layouts compatible with a two-vector tuple. The code does not dereference raw pointers or access memory directly.

## Dependencies

The chunk depends on definitions and compiler features established elsewhere in `core_arch` and the Rust compiler:

- NEON vector aliases such as `poly8x8_t`, `poly8x16_t`, `poly16x4_t`, `poly16x8_t`, `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, `int8x8_t`, `int8x16_t`, `int16x4_t`, `int16x8_t`, `int32x2_t`, `int32x4_t`, `uint8x8_t`, `uint8x16_t`, `uint16x4_t`, `uint16x8_t`, `uint32x2_t`, and `uint32x4_t`.
- Pair-return struct aliases such as `poly8x8x2_t`, `poly8x16x2_t`, `poly16x4x2_t`, `poly16x8x2_t`, `float16x4x2_t`, `float16x8x2_t`, `float32x2x2_t`, `float32x4x2_t`, and the corresponding signed/unsigned integer pair types.
- `simd_shuffle!`, which provides compile-time vector lane selection across two input vectors.
- `transmute`, imported earlier in the file, used to reinterpret a two-vector tuple as the generated NEON pair type.
- `#[target_feature]`, `#[cfg]`, `#[cfg_attr]`, stability attributes, and the stdarch test-only `assert_instr` machinery.

## Risks and Maintenance Notes

- The line range starts in the middle of a function. A chunk-local reader cannot fully validate `vuzpq_u32`; the opening attributes, signature, input reversal, and initial shuffle masks are before line 69464.
- The generated little-endian and big-endian duplicate definitions share names and signatures. Any generator or manual edit must keep the `cfg(target_endian)` guards mutually exclusive or the file would define duplicate Rust items.
- The big-endian correction is easy to break because it depends on reversing inputs before the logical operation and reversing each returned vector after `transmute`. Omitting either side would preserve type correctness while changing lane semantics.
- The implementation assumes the pair-return `...x2_t` structs are layout-compatible with `(vector, vector)` for `transmute`. A change to type definitions outside this chunk would affect every function here.
- `simd_shuffle!` masks are width-specific. Copying masks across 8-, 16-, and 32-bit element families can compile only when lengths match, but semantically wrong lane order may still pass type checking in same-width families.
- Instruction assertions vary by type and architecture. Some zip intrinsics assert `vtrn` or `vorr` on 32-bit Arm rather than the mnemonic in the function name, so tests are intentionally tied to backend lowering choices and not just source-level operation names.
- FP16 intrinsics are feature-gated separately from regular NEON and excluded for Arm64EC. Consumers or documentation generators should not infer that every function in this zip family has the same target coverage.
- This is generated source. The practical maintenance path is likely to adjust the generator or intrinsic specification rather than editing this block directly.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of the big-endian `vuzpq_u32` implementation whose closing lines appear at 69464-69468.
- Earlier chunks define the imports, vector type aliases, pair-return structs, target module context, and most of the larger `vtrn` and `vuzp` families that establish the pattern reused here.
- The generator or source specification that produced this repeated intrinsic block is outside this chunk; it is needed to understand why particular Arm test assertions are chosen for each type.
- The runtime and codegen behavior of `simd_shuffle!`, `transmute`, `#[target_feature]`, and `assert_instr` is provided by Rust compiler/stdarch infrastructure outside this source range.
- There is no following chunk for this file: the requested range ends at the physical end of `generated.rs`.
