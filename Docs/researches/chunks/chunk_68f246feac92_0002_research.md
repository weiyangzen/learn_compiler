# Chunk Research: chunk_68f246feac92_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512dq.rs`
Line range: 5438-11159

## Scope

This chunk is the tail half of the AVX-512DQ x86 intrinsic wrapper module. It begins inside the body of `_mm_range_ps` whose signature is just before the requested range, then defines the remaining range wrappers, all reduce wrappers, all fpclass wrappers, the `unsafe extern "C"` declarations for LLVM x86 AVX-512DQ intrinsics, and the complete `#[cfg(test)] mod tests` body through the file end.

The production APIs in this chunk are stable Rust stdarch intrinsics for AVX-512DQ and, for 128/256-bit vector forms, AVX-512VL. They expose Intel-style names, validate immediate operands with compile-time assertions, translate Rust SIMD wrapper types into lane vector types, call LLVM intrinsics, and translate results back.

## APIs

Visible public wrapper groups:

- Range single-precision packed wrappers: `_mm_mask_range_ps`, `_mm_maskz_range_ps`, `_mm256_range_ps`, `_mm256_mask_range_ps`, `_mm256_maskz_range_ps`, `_mm512_range_ps`, `_mm512_mask_range_ps`, `_mm512_maskz_range_ps`. The unmasked `_mm_range_ps` body is visible, but its signature and docs begin at line 5437 just outside this chunk.
- Range scalar double wrappers: `_mm_range_round_sd`, `_mm_mask_range_round_sd`, `_mm_maskz_range_round_sd`, `_mm_mask_range_sd`, `_mm_maskz_range_sd`.
- Range scalar single wrappers: `_mm_range_round_ss`, `_mm_mask_range_round_ss`, `_mm_maskz_range_round_ss`, `_mm_mask_range_ss`, `_mm_maskz_range_ss`.
- Reduce packed double wrappers: `_mm512_reduce_round_pd`, `_mm512_mask_reduce_round_pd`, `_mm512_maskz_reduce_round_pd`, `_mm_reduce_pd`, `_mm_mask_reduce_pd`, `_mm_maskz_reduce_pd`, `_mm256_reduce_pd`, `_mm256_mask_reduce_pd`, `_mm256_maskz_reduce_pd`, `_mm512_reduce_pd`, `_mm512_mask_reduce_pd`, `_mm512_maskz_reduce_pd`.
- Reduce packed single wrappers: `_mm512_reduce_round_ps`, `_mm512_mask_reduce_round_ps`, `_mm512_maskz_reduce_round_ps`, `_mm_reduce_ps`, `_mm_mask_reduce_ps`, `_mm_maskz_reduce_ps`, `_mm256_reduce_ps`, `_mm256_mask_reduce_ps`, `_mm256_maskz_reduce_ps`, `_mm512_reduce_ps`, `_mm512_mask_reduce_ps`, `_mm512_maskz_reduce_ps`.
- Reduce scalar double wrappers: `_mm_reduce_round_sd`, `_mm_mask_reduce_round_sd`, `_mm_maskz_reduce_round_sd`, `_mm_reduce_sd`, `_mm_mask_reduce_sd`, `_mm_maskz_reduce_sd`.
- Reduce scalar single wrappers: `_mm_reduce_round_ss`, `_mm_mask_reduce_round_ss`, `_mm_maskz_reduce_round_ss`, `_mm_reduce_ss`, `_mm_mask_reduce_ss`, `_mm_maskz_reduce_ss`.
- FP-class mask wrappers: packed double `_mm_fpclass_pd_mask`, `_mm_mask_fpclass_pd_mask`, `_mm256_fpclass_pd_mask`, `_mm256_mask_fpclass_pd_mask`, `_mm512_fpclass_pd_mask`, `_mm512_mask_fpclass_pd_mask`; packed single `_mm_fpclass_ps_mask`, `_mm_mask_fpclass_ps_mask`, `_mm256_fpclass_ps_mask`, `_mm256_mask_fpclass_ps_mask`, `_mm512_fpclass_ps_mask`, `_mm512_mask_fpclass_ps_mask`; scalar `_mm_fpclass_sd_mask`, `_mm_mask_fpclass_sd_mask`, `_mm_fpclass_ss_mask`, `_mm_mask_fpclass_ss_mask`.

The `unsafe extern "C"` block declares LLVM intrinsic bindings for conversion families defined earlier in the file, plus the range/reduce/fpclass wrappers visible here:

- `vcvt*`, `vcvtt*`, and unsigned `vcvtu*`/`vcvttu*` conversion bindings for 128/256/512-bit forms.
- `vrangepd_*`, `vrangeps_*`, `vrangesd`, `vrangess`.
- `vreducepd_*`, `vreduceps_*`, `vreducesd`, `vreducess`.
- `vfpclasspd_*`, `vfpclassps_*`, `vfpclasssd`, `vfpclassss`.

The test module defines many `#[simd_test]` functions covering APIs from both this chunk and earlier chunks of the same file. Tests before roughly line 10241 exercise earlier bitwise, broadcast, extract/insert, conversion, integer multiply, mask-register, and mov-mask wrappers. Tests from roughly 10241 onward exercise the range, reduce, and fpclass wrappers defined in or adjacent to this chunk.

## Control Flow

The wrappers are shallow and mostly follow three patterns:

- Unmasked forms validate immediates and delegate to mask forms with an undefined or zero source plus an all-ones mask. For example reduce wrappers use `_mm*_undefined_*()` for passthrough lanes, while range wrappers use zero vectors where the all-ones mask makes the source irrelevant.
- Maskz forms validate immediates and delegate to mask forms with an all-zero source so masked-off elements become zero.
- Mask forms perform the actual unsafe call: convert `__m128*`/`__m256*`/`__m512*` values to lane vectors with `as_f32x*` or `as_f64x*`, call the matching LLVM intrinsic, and `transmute` the returned lane vector into the public SIMD wrapper type.

Range wrappers use 4-bit `IMM8` controls. Lower two bits choose min/max/absolute-min/absolute-max, and upper two bits control sign behavior. Round variants also accept `SAE` and call 512-bit or scalar LLVM intrinsics with explicit suppress-all-exceptions/rounding control. Non-round variants pass `_MM_FROUND_CUR_DIRECTION` to the LLVM intrinsic where a rounding/SAE operand is still required.

Reduce wrappers use 8-bit `IMM8` controls and optionally `SAE`. Packed 128/256-bit variants require `avx512dq,avx512vl` and call no-SAE 128/256 LLVM intrinsics. Packed 512-bit and scalar round variants include an explicit `SAE` operand. Scalar reduce/range variants preserve upper lanes from operand `a` according to the Intel operation semantics while only computing or masking the low element.

FP-class wrappers either call the LLVM fpclass intrinsic directly or compute masking in Rust with bitwise `& k1`. Packed mask wrappers are pure result-mask filters. Scalar mask wrappers call LLVM masked scalar fpclass intrinsics directly; scalar unmasked wrappers delegate with `0xff`.

The tests are straight-line assertions. Each test constructs vectors or masks, calls one intrinsic variant, builds the expected value, and compares with `assert_eq_m*` helpers or `assert_eq_const`. The `#[simd_test(enable = "...")]` attribute controls CPU feature gating for each test.

## State

There is no persistent runtime state in the production wrappers. State is carried entirely through vector values, mask arguments, const generic immediates, target-feature attributes, and MXCSR rounding state when `_MM_FROUND_CUR_DIRECTION` is passed.

Important state details:

- Const generics are part of the API contract. `static_assert_uimm_bits!(IMM8, 4)` is used for range controls, `static_assert_uimm_bits!(IMM8, 8)` for reduce/fpclass controls, `static_assert_sae!(SAE)` for SAE-only operands, and earlier conversion wrappers use rounding assertion macros through LLVM bindings declared here.
- Mask width depends on lane count: `__mmask8` for double packed up to 512-bit and single packed up to 256-bit, `__mmask16` for 512-bit single packed operations.
- Masked-off lanes in mask forms come from `src`; masked-off lanes in maskz forms come from zero vectors. For unmasked wrappers, all mask bits are enabled so any undefined source is not observable if LLVM and hardware obey mask semantics.
- Test constants `OPRND1_64`, `OPRND2_64`, `AND_64`, `ANDN_64`, `OR_64`, `XOR_64`, and 32-bit analogues are fixed bit-pattern float values used to verify bitwise operations defined earlier in the file.

## Dependencies

The chunk depends on Rust core/stdarch infrastructure defined outside this line range:

- SIMD public types and masks: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512`, `__m512d`, `__m512i`, `__mmask8`, `__mmask16`.
- Lane vector types: `f32x4`, `f32x8`, `f32x16`, `f64x2`, `f64x4`, `f64x8`, `i64x2`, `i64x4`, `i64x8`, `u64x2`, `u64x4`, `u64x8`.
- Constructors and helpers from earlier chunks or imported x86 modules: `_mm*_set*`, `_mm*_undefined_*`, `_MM_FROUND_*`, `static_assert_*` macros, `assert_instr`, `#[target_feature]`, `#[rustc_legacy_const_generics]`, `#[stable]`, `simd_test`, and assertion helpers such as `assert_eq_m512`.
- LLVM intrinsic names from `#[link_name = "llvm.x86.avx512..."]`. Correctness depends on LLVM preserving the declared ABI, lane ordering, mask semantics, and immediate operand interpretation.
- Public wrappers earlier in the file call conversion LLVM bindings declared in this chunk, so this extern block is a cross-file-section dependency for code above the chunk as well as for code in the chunk.

## Risks And Edge Cases

- The chunk starts inside `_mm_range_ps`; a merged report must include line 5437 from the previous chunk to document that function signature and attributes cleanly.
- Most wrappers use `unsafe { transmute(...) }`. This relies on exact layout equivalence between public SIMD wrapper types and lane vector types. Any type-layout or ABI drift would affect many functions at once.
- Unmasked wrappers that seed `src` with `_mm*_undefined_*()` rely on full all-ones masks. A mask-width mismatch, wrong all-ones constant, or LLVM mask interpretation bug could expose undefined lane values.
- Immediate validation is compile-time only through const generics/macros. The wrappers do not perform runtime validation and intentionally cannot accept dynamic immediates.
- Round/reduce comments list rounding choices under `IMM8`, while `SAE` is a separate const parameter in round forms. The hardware encoding combines operation bits and rounding/exception bits in subtle ways, so documentation and tests need to stay aligned with Intel and LLVM semantics.
- Scalar range/reduce semantics are easy to get wrong: the low lane is operated on, masked, or zeroed, while upper lanes are copied from `a` rather than `src` in some Intel scalar instructions. The tests cover representative masked-off low-lane behavior but do not exhaust upper-lane edge cases for every wrapper.
- FP-class tests mainly use infinity and selected masks (`0x18`). Other categories such as QNaN, SNaN, denormal, signed zero, and negative finite values are documented but not exhaustively tested here.
- The test module is large and covers many earlier APIs. Failures in this chunk's test module are not necessarily attributable to wrappers defined in this line range.

## Unresolved Cross-Chunk References

- `_mm_range_ps` begins at line 5437, just before this chunk. Its signature and attributes must be resolved from the previous chunk even though its body is visible here.
- The packed double range wrappers, 512-bit range-round wrappers, bitwise wrappers, broadcast/extract/insert wrappers, conversion wrappers, mask-register wrappers, mov-mask wrappers, and multiply wrappers tested here are defined before line 5438.
- Imports and type aliases at the top of `avx512dq.rs` are outside this chunk. They determine which architecture helpers, macros, vector lane types, and assertion utilities are in scope.
- The LLVM extern block declarations serve wrappers both above and within this chunk. A complete per-file report should connect each earlier conversion wrapper to the matching `vcvt*`/`vcvtt*` binding declared here.
- Target-feature availability and stabilization context are encoded on each wrapper, but the broader module-level gating and crate feature organization are outside this slice.
