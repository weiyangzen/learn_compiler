# Chunk Research: chunk_59324c8b29dd_0004

Source: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 21270-27876

## Scope

This chunk is a generated ARM/AArch64 NEON intrinsic block. It starts in the tail of the `vld1_*` load family, covers most of the `vld2_*`, `vld3_*`, and `vld4_*` load families, includes `vldrq_p128`, and begins the `vmax_*` vector maximum family. The chunk ends before the full `vmax_u32` body is visible, so that item is a cross-chunk continuation.

## APIs Covered

- `vld1_p16_x2`, `vld1_p16_x3`, `vld1_p16_x4`, `vld1q_p16_x2`, `vld1q_p16_x3`, and `vld1q_p16_x4` load multiple single-element polynomial-16 structures into tuple vector return types with `crate::ptr::read_unaligned(a.cast())`.
- Private ARM-only `vld1_*` helper wrappers expose LLVM `llvm.arm.neon.vld1.*` intrinsics for integer, float32, and float16 vectors, with an alignment const generic or explicit alignment parameter.
- `vld1q_dup_p64` loads one polynomial 64-bit lane via `vld1q_lane_p64::<0>` and duplicates it with `simd_shuffle!(x, x, [0, 0])`.
- `vld2_dup_*`, `vld2q_dup_*`, `vld2_*`, `vld2q_*`, `vld2_lane_*`, and `vld2q_lane_*` expose two-register deinterleaving, duplicate, and lane-load forms for `f16`, `f32`, signed integers, unsigned integers, and polynomial types.
- `vld3_dup_*`, `vld3q_dup_*`, `vld3_*`, `vld3q_*`, `vld3_lane_*`, and `vld3q_lane_*` repeat the same pattern for three-register tuple return types.
- `vld4_dup_*`, `vld4q_dup_*`, `vld4_*`, `vld4q_*`, `vld4_lane_*`, and `vld4q_lane_*` repeat the pattern for four-register tuple return types.
- `vldrq_p128` loads a `p128` directly from `*const p128` with `*a`.
- `vmax_f16`, `vmaxq_f16`, `vmax_f32`, and `vmaxq_f32` call target-specific LLVM floating maximum intrinsics.
- `vmax_s8`, `vmaxq_s8`, `vmax_s16`, `vmaxq_s16`, `vmax_s32`, `vmaxq_s32`, `vmax_u8`, `vmaxq_u8`, `vmax_u16`, and `vmaxq_u16` implement integer maxima using `simd_ge` masks and `simd_select`.

## Control Flow and Implementation Patterns

The chunk has no dynamic branching beyond SIMD selection. Each public intrinsic is a thin wrapper with target attributes, optional compile-time immediate validation, and one direct implementation expression.

Load wrappers use several recurring strategies:

- Direct unaligned aggregate reads for tuple-like loads where the Rust representation can be read from memory (`vld1_p16_x*`, some 64-bit tuple loads on non-ARM).
- Direct LLVM intrinsic calls through `unsafe extern "unadjusted"` blocks for ARM-specific or AArch64-specific lowering. ARM forms generally pass `*const i8` plus an element-size immediate; AArch64 forms usually pass typed pointers and encode the lane as `i64`.
- `crate::core_arch::macros::deinterleaving_load!` on non-ARM for several `vld3*` and `vld4*` normal loads, giving the macro responsibility for deinterleaving memory into tuple vector registers.
- Type forwarding by `transmute`, where unsigned and polynomial APIs reuse signed implementations with identical bit layouts.
- Lane wrappers validate `LANE` using `static_assert_uimm_bits!` before passing lane immediates to LLVM or to the signed implementation they wrap.

The `vmax_*` wrappers use two patterns. Floating-point maxima call LLVM intrinsics (`llvm.arm.neon.vmaxs.*` or `llvm.aarch64.neon.fmax.*`) to preserve architecture floating semantics. Integer maxima avoid explicit LLVM declarations and compute a comparison mask with `simd_ge`, then select either `a` or `b`.

## State and Safety

There is no persistent runtime state. State exists only in input pointers, vector tuple arguments, compile-time const generic lane indices, and target-feature/cfg metadata.

Most load APIs are `pub unsafe fn` because callers must provide valid readable memory for the exact structure size implied by the intrinsic. Some implementations use unaligned reads, but that does not remove requirements that the pointer be non-null, dereferenceable, and valid for the full aggregate. `vldrq_p128` uses `*a`, not `read_unaligned`, so alignment requirements for `p128` are especially visible in this chunk.

Lane-load APIs preserve prior vector tuple state through parameter `b`, replacing only the requested lane across the tuple registers. Incorrect lane constants are rejected at compile time by `static_assert_uimm_bits!` where the function body is visible.

Target-feature gating is part of the safety contract. Most APIs require `neon`; ARM forms often also require `v7` or `v8`; polynomial 64-bit paths use `neon,aes`; float16 paths use `fp16` and are marked under `stdarch_neon_f16` or `stdarch_neon_fp16`, with `cfg(not(target_arch = "arm64ec"))` exclusions on several f16 APIs.

## Dependencies

- Vector and tuple aliases such as `float16x4x2_t`, `int8x16x4_t`, `poly16x8x3_t`, and related scalar polynomial aliases (`p8`, `p16`, `p64`, `p128`) are defined outside this chunk.
- Compiler/standard intrinsics and helpers: `simd_ge`, `simd_select`, `simd_shuffle!`, `transmute`, `u64x2::splat`, and `crate::ptr::read_unaligned`.
- Generated macro dependency: `crate::core_arch::macros::deinterleaving_load!`.
- Compile-time validation macro: `static_assert_uimm_bits!`.
- LLVM intrinsic symbols referenced by `link_name`, including `llvm.arm.neon.vld*`, `llvm.aarch64.neon.ld*r`, `llvm.aarch64.neon.ld*lane`, and `llvm.*.neon.fmax/vmaxs`.
- Attribute/test infrastructure: `#[target_feature]`, `#[cfg_attr(..., assert_instr(...))]`, stability attributes, and `#[rustc_legacy_const_generics]`.

## Risks and Edge Cases

- The generated ARM and non-ARM definitions intentionally reuse the same Rust API names behind mutually exclusive `cfg` gates. Any cfg mistake can create duplicate definitions or missing APIs for a target.
- The ARM LLVM wrappers pass element-size immediates such as `1`, `2`, `4`, or `8`; a generator error in those constants would silently change load interpretation.
- Many unsigned and polynomial wrappers are pure bit reinterpretations of signed implementations. That is efficient but depends on exact ABI/layout compatibility of all tuple vector aliases.
- `vldrq_p128` performs a direct dereference. Unlike many neighboring load helpers, this can be alignment-sensitive and is more obviously UB for invalid or misaligned input.
- AArch64 lane wrappers use `i64` lane immediates while ARM wrappers use `i32`; generator consistency matters for LLVM signature matching.
- Some f16 APIs are unstable and excluded for `arm64ec`; cross-target API availability is intentionally uneven and should be checked with target-specific tests.
- The integer `vmax_*` implementation uses `a >= b` followed by select. This preserves a deterministic tie choice of `a`; any future rewrite to a different intrinsic must preserve observable semantics where relevant.

## Unresolved Cross-Chunk References

- The chunk begins mid-`vld1` section; preceding docs and earlier `vld1_*` APIs are outside this range.
- `vld1q_lane_p64`, used by `vld1q_dup_p64`, is defined outside this chunk.
- Type aliases, tuple struct field definitions, and helper macros/intrinsics are external to this chunk.
- The `vmax_u32` item starts at the end of the range but its full attributes/body continue in the next chunk.
- The full generated-family context for adjacent `vld1`, subsequent `vmax`, and later arithmetic/compare intrinsics must be resolved in neighboring chunk reports before producing a merged per-file report.
