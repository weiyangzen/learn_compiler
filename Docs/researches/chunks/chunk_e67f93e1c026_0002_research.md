# Chunk Research: chunk_e67f93e1c026_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/arm_shared/neon/generated.rs`
Line range: 7356-14369

## Scope

This chunk is a middle slice of the generated Rust `core_arch` Arm shared NEON intrinsic bindings. The file header outside this range says the file is automatically generated from `crates/stdarch-gen-arm/spec/`; this chunk should therefore be treated as generated API surface rather than hand-authored logic.

The range starts inside the body of `vcltz_f16` and continues through NEON wrappers for compare/count, combine/create, convert, dot product, duplicate, XOR, and vector extract operations. It ends mid-body in the big-endian implementation of `vext_u16`, so the final function is only partially visible in this chunk.

## APIs Defined

The chunk defines public Rust intrinsic wrappers over Arm NEON operations, with repeated variants for lane width, signedness, polynomial types, vector size, target endian, and architecture feature support.

- `vcltzq_f16` compares half-precision float lanes with zero and returns `uint16x8_t` masks. The start of the chunk also contains the tail of `vcltz_f16` from the previous chunk.
- `vclz_*` and `vclzq_*` count leading zero bits for signed and unsigned 8/16/32-bit vector lanes. Signed forms call `simd_ctlz` directly; unsigned forms reinterpret through the signed equivalents.
- `vcnt_*` and `vcntq_*` count set bits for signed, unsigned, and polynomial 8-bit lanes. Signed forms call `simd_ctpop`; unsigned and polynomial forms reinterpret through signed wrappers.
- `vcombine_*` joins two narrow vectors into one wider vector for float, signed, unsigned, and polynomial lane types. Most variants have separate little-endian and big-endian definitions under the same public name.
- `vcreate_*` constructs 64-bit-wide vector types from a `u64` by `transmute`, including float, signed, unsigned, and polynomial vector aliases. `vcreate_p64` requires `neon,aes`.
- `vcvt_*` and `vcvtq_*` convert among float16, float32, signed integers, and unsigned integers. Simple same-width conversions mostly use `simd_cast`; fixed-point scaled conversions use const generic `N` and LLVM NEON extern intrinsics.
- `vdot_*`, `vdotq_*`, `vdot_lane_*`, and `vdot_laneq_*` expose signed and unsigned dot-product vector and indexed forms under `neon,dotprod`.
- `vdup_lane_*`, `vdupq_lane_*`, `vdup_laneq_*`, and `vdupq_laneq_*` duplicate one selected lane into a scalar-width or vector-width result. Lane indices are const generic parameters with compile-time validation.
- `vdup_n_*` and `vdupq_n_*` create vectors with all lanes set to one scalar value. The chunk also defines private helper functions `vdup_n_f32_vfp4` and `vdupq_n_f32_vfp4`.
- `veor_*` and `veorq_*` expose vector bitwise XOR for signed and unsigned integer vector aliases.
- `vext_*` and `vextq_*` extract a vector from concatenated input vectors using const generic byte/lane offsets. This family begins in the chunk and continues after it.

The public functions use Rust NEON type aliases from surrounding module context, such as `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, `int8x8_t`, `int8x16_t`, `uint8x8_t`, `uint8x16_t`, `poly8x8_t`, `poly16x8_t`, and related signed/unsigned 16/32/64-bit aliases.

## Control Flow

There is no complex branching in the runtime bodies. Control flow is mostly encoded at compile time through `cfg`, `cfg_attr`, target features, const generic assertions, and architecture-specific extern linkage.

Common wrapper patterns in this chunk:

- Direct SIMD operation: wrappers call compiler SIMD helpers such as `simd_lt`, `simd_ctlz`, `simd_ctpop`, `simd_cast`, `simd_xor`, or `simd_shuffle!`.
- Reinterpret delegation: unsigned or polynomial variants frequently call signed variants after `transmute`, or call `vreinterpret*` helpers before and after a lower-level intrinsic.
- Endian-specialized implementation: little-endian versions usually apply the operation directly; big-endian versions reverse input lane order with `simd_shuffle!`, perform the operation, then reverse the result.
- Const-generic immediate validation: lane or shift parameters use `static_assert!` or `static_assert_uimm_bits!` before reaching the generated instruction wrapper.
- LLVM intrinsic call: fixed-point `vcvt_n_*` wrappers and vector `vdot_*` wrappers declare `unsafe extern "unadjusted"` functions with `link_name` attributes that select either `llvm.arm.*` or `llvm.aarch64.*`.
- Degenerate extraction: `vext_s64` and `vext_u64` are unsafe public functions but only permit `N == 0` and return the first argument, matching a no-op extract.

The indexed dot-product functions compose several local APIs: they reinterpret the index vector to 32-bit lanes, duplicate the selected lane with a `vdup*` helper, reinterpret back to 8-bit lanes, then call the vector dot-product function.

## State And Data Effects

The chunk defines inline, target-feature-gated wrappers only. It has no module-level mutable state and no persistent data structures.

Observable effects are through values returned by SIMD operations:

- Comparison and count wrappers return lane-wise masks or counts.
- Combine/create/duplicate/extract wrappers rearrange lane data without accessing memory.
- Conversion wrappers return numerically converted vectors; scaled fixed-point conversions use `N` as the immediate number of fractional bits.
- Dot-product wrappers accumulate products into the `a` accumulator operand and return the resulting vector.
- XOR wrappers return bitwise-exclusive-or results.

The primary "state" carried by the chunk is type- and target-level API metadata: `#[target_feature]`, `#[stable]`/`#[unstable]`, `#[cfg(not(target_arch = "arm64ec"))]`, `#[rustc_legacy_const_generics]`, and test-only `assert_instr` expectations. These attributes determine whether a wrapper exists, what CPU feature must be enabled to call it, what stability gate applies, and what machine instruction tests should assert.

## Dependencies

- The chunk relies on `use super::*` from the file prelude for NEON vector type aliases, polynomial scalar aliases (`p8`, `p16`), `f16`, vector constructors such as `f16x4::new`, reinterpret helpers such as `vreinterpret_s32_s8`, and macros/helpers including `static_assert!`, `static_assert_uimm_bits!`, and `simd_shuffle!`.
- It depends on Rust compiler SIMD intrinsics/macros visible from the surrounding `core_arch` implementation, including `simd_lt`, `simd_ctlz`, `simd_ctpop`, `simd_cast`, `simd_xor`, and `transmute`.
- LLVM backend intrinsic names are hard-coded in fixed-point conversion and dot-product wrappers, for example `llvm.arm.neon.vcvtfxs2fp.*`, `llvm.aarch64.neon.vcvtfp2fxu.*`, `llvm.arm.neon.sdot.*`, and `llvm.aarch64.neon.udot.*`.
- Target configuration drives API availability: `target_arch = "arm"` often adds `v7`, `v8`, `fp16`, or `vfp4`; non-Arm 32-bit targets use AArch64/Arm64EC intrinsic names; several float16 APIs are excluded on `arm64ec`.
- Test builds depend on `stdarch_test::assert_instr` imported near the file start to verify expected assembly mnemonics such as `clz`, `cnt`, `vcvt`, `scvtf`, `fcvtzs`, `sdot`, `udot`, `dup`, `eor`, and `ext`.

## Risks And Invariants

- Generated-file invariant: manual edits to this chunk risk divergence from the Arm intrinsic spec generator. Behavioral changes should be made in the generator specification and regenerated.
- ABI and LLVM-linkage risk: extern declarations use `unsafe extern "unadjusted"` with exact vector signatures and `link_name` strings. A wrong signature, architecture gate, or intrinsic name would compile incorrectly or fail during codegen.
- Endian correctness is subtle. Many functions intentionally define duplicate public names behind mutually exclusive `#[cfg(target_endian = "...")]`; the big-endian paths reverse lanes before and after the core operation. Missing one reversal would produce valid-looking but lane-swapped results.
- Const generic bounds are part of the safety contract for immediate instructions. `static_assert_uimm_bits!(LANE, bits)` and `static_assert!(N >= ... && N <= ...)` prevent invalid instruction immediates from reaching backend intrinsics.
- Several safe public functions contain internal `unsafe` blocks. Soundness depends on vector type layout compatibility for `transmute`, valid SIMD shuffle indices, and correct target-feature gating.
- `vext_s64` and `vext_u64` are public `unsafe fn` even though their implementation is a no-op. Their safety docs are generic "Neon intrinsic unsafe"; callers still must satisfy target-feature requirements.
- Stability attributes differ by architecture and feature family. Non-Arm NEON APIs are often stable since `1.59.0`, float16 APIs are stable under `stdarch_neon_fp16` since `1.94.0`, dot-product APIs remain unstable under `stdarch_neon_dotprod`, and Arm 32-bit NEON APIs are gated by `stdarch_arm_neon_intrinsics`.

## Unresolved Cross-Chunk References

- Lines before 7356 contain the doc attributes, feature gates, and function signature for `vcltz_f16`; this chunk starts at its final `simd_lt` body expression.
- File-level imports, the generated-file warning, type definitions, macro definitions, and helper implementations are outside this chunk. This report infers them from visible use sites and the file prelude.
- The complete `vext_u16` big-endian body is not fully inside the requested range. Lines after 14369 finish the `simd_shuffle!` call, reverse the result, close the function, and continue with further `vext` variants such as `vextq_u32`.
- Additional NEON intrinsic families before and after this range are needed for a complete per-file API inventory. This chunk should not be treated as the final merged report for `generated.rs`.
