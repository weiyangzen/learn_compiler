# Chunk Research: chunk_0610521f37ee_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bw.rs`
Line range: 1-4986

## Scope

This chunk is the opening slice of Rust's `core_arch` AVX-512BW x86 intrinsic implementation. It imports SIMD vector types/helpers, x86 intrinsic definitions, low-level SIMD intrinsics, and `ptr`; within this range `ptr` is only a forward dependency for later code outside the chunk.

The visible API surface is a large set of stable AVX-512BW byte/word intrinsics for `__m512i`, plus AVX-512VL masked forms for `__m256i` and `__m128i`. The chunk covers arithmetic, saturation arithmetic, min/max, multiply, and comparison mask operations on packed 8-bit and 16-bit integer lanes. Most functions are `pub const fn` guarded by `#[target_feature(enable = "avx512bw")]` or `#[target_feature(enable = "avx512bw,avx512vl")]` and `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`; the rounded high multiply family `_mm*_mulhrs_epi16` is non-const in this range because it calls an LLVM intrinsic wrapper declared later in the same source file.

The range ends in the attributes for `_mm512_cmp_epi8_mask<const IMM8: i32>` but before that function's signature on line 4989. Therefore the requested slice is not a complete Rust module fragment, even though the last fully defined function is `_mm_mask_cmp_epi16_mask` ending on line 4978.

## APIs Defined

- Lines 18-218 define absolute-value intrinsics for packed signed `i16` and `i8`: `_mm512_abs_epi16`, `_mm512_abs_epi8`, and masked/maskz 512-bit, 256-bit, and 128-bit variants. The 512-bit base functions compute `a > 0 ? a : -a`; narrower masked variants reuse existing SSSE3/AVX2 base intrinsics such as `_mm_abs_epi16`, `_mm_abs_epi8`, `_mm256_abs_epi16`, and `_mm256_abs_epi8`.
- Lines 230-1439 define wrapping add/sub and saturating add/sub for packed `i16` and `i8`: `_mm512_add_epi16`, `_mm512_add_epi8`, `_mm512_sub_epi16`, `_mm512_sub_epi8`, `_mm512_adds_*`, and `_mm512_subs_*`, plus masked/maskz variants for 512/256/128-bit widths. Unsigned saturation uses `u16x32`/`u8x64`; signed saturation uses `i16x32`/`i8x64`.
- Lines 1454-1880 define 16-bit multiply families. `_mm512_mulhi_epu16` and `_mm512_mulhi_epi16` widen lanes to 32-bit, multiply, shift right 16, then narrow back. `_mm512_mulhrs_epi16` calls `vpmulhrsw` for signed high rounded multiply. `_mm512_mullo_epi16` uses lane-wise multiply and keeps the low 16 bits. All have 512/256/128 masked and maskz variants.
- Lines 1895-2696 define packed min/max for unsigned and signed `u16`, `u8`, `i16`, and `i8` lanes. Base 512-bit functions call `simd_imax` or `simd_imin`; masked forms select between computed values and `src` or zero vectors.
- Lines 2711-4427 define fixed-predicate comparison mask intrinsics for `<`, `>`, `<=`, `>=`, `==`, and `!=` over signed and unsigned 8-bit/16-bit lanes. Unmasked variants generally compute the predicate directly with `simd_lt`, `simd_gt`, `simd_le`, `simd_ge`, `simd_eq`, or `simd_ne` and return `simd_bitmask(...)`. Masked variants delegate to the generic immediate compare helpers using constants such as `_MM_CMPINT_LT`, `_MM_CMPINT_LE`, `_MM_CMPINT_NLE`, `_MM_CMPINT_NLT`, `_MM_CMPINT_EQ`, and `_MM_CMPINT_NE`.
- Lines 4440-4978 define generic immediate comparison helpers for unsigned 16-bit, unsigned 8-bit, and signed 16-bit lanes: `_mm512_cmp_epu16_mask`, `_mm512_mask_cmp_epu16_mask`, `_mm256_cmp_epu16_mask`, `_mm256_mask_cmp_epu16_mask`, `_mm_cmp_epu16_mask`, `_mm_mask_cmp_epu16_mask`, the corresponding `epu8` set, and the corresponding `epi16` set. Each takes `const IMM8: i32`, enforces `static_assert_uimm_bits!(IMM8, 3)`, and maps values 0-7 to equal, less-than, less-or-equal, false, not-equal, greater-or-equal, greater-than, and true.
- Lines 4980-4986 begin the documentation and attributes for `_mm512_cmp_epi8_mask<const IMM8: i32>`, but that API is not fully visible in this chunk.

All visible public functions are safe Rust APIs whose bodies contain internal `unsafe` blocks for vector reinterpretation and SIMD intrinsic calls. The public safety contract is enforced by `#[target_feature]`; callers must execute these intrinsics only when the corresponding CPU features are available or from a context already compiled with those features.

## Control Flow

The chunk has no loops and no external I/O. Most control flow is a shallow wrapper pattern:

1. Convert `__m512i`, `__m256i`, or `__m128i` into a lane-typed SIMD vector with methods such as `as_i16x32`, `as_u8x64`, or `as_i8x16`.
2. Compute a lane-wise operation with `simd_add`, `simd_sub`, `simd_saturating_add`, `simd_saturating_sub`, `simd_mul`, `simd_shr`, `simd_imax`, `simd_imin`, or comparison helpers.
3. For writemask functions, use `simd_select_bitmask(k, computed, src_lanes)` so disabled lanes preserve `src`.
4. For zeromask functions, use `simd_select_bitmask(k, computed, ZERO)` so disabled lanes become zero.
5. Reinterpret the result back to the Intel intrinsic return type with `transmute` or `.as_m512i()`.

The generic immediate compare functions contain the main branch-like logic in this slice. Their `match IMM8` arms encode the Intel compare immediate semantics; masked variants first expand the input mask to all-ones/all-zeroes lane vectors and combine it with the selected predicate via `simd_and`. The `_ =>` arm represents immediate value 7 after the 3-bit assertion and returns all-true or the input mask.

Fixed-predicate masked comparison wrappers are intentionally thin and call the generic immediate compare functions. This creates local dependencies where earlier fixed wrappers call generic helpers defined later in this same chunk.

## State And Data Effects

- The functions are pure vector computations. They do not mutate memory, global state, CPU flags visible to Rust, or the input vectors.
- Mask arguments are value state only. `__mmask8`, `__mmask16`, `__mmask32`, and `__mmask64` choose which byte/word lanes are updated and which are copied or zeroed.
- Results are lane-local except for `simd_bitmask`, which compresses per-lane comparison booleans into an AVX-512 mask integer.
- Arithmetic follows the intrinsic family semantics: plain add/sub and low multiply wrap by lane width, saturating operations clamp to the signed or unsigned lane range, high multiply extracts upper 16 bits after widening, and rounded high multiply is delegated to the target intrinsic `vpmulhrsw`.
- The chunk relies on Rust const-eval support for most intrinsics. The non-const `mulhrs` functions are the visible exception.

## Dependencies

- `crate::core_arch::simd::*` supplies lane vector types such as `i16x32`, `u16x32`, `i8x64`, `u8x64`, and their narrower AVX/VL counterparts.
- `crate::core_arch::x86::*` supplies public x86 SIMD types (`__m512i`, `__m256i`, `__m128i`, mask aliases) and lower-width intrinsics reused by mask wrappers, including SSSE3/SSE2/AVX2 helpers like `_mm_abs_epi16`, `_mm_add_epi8`, `_mm256_sub_epi16`, `_mm_mullo_epi16`, and `_mm256_mulhrs_epi16`.
- `crate::intrinsics::simd::*` supplies `simd_select`, `simd_select_bitmask`, `simd_bitmask`, `simd_cast`, arithmetic, comparison, min/max, shifts, and boolean operations.
- The `static_assert_uimm_bits!` macro and compare immediate constants such as `_MM_CMPINT_LT` are imported through the broader `core_arch`/x86 module context.
- `#[cfg_attr(test, assert_instr(...))]` depends on `stdarch_test::assert_instr` in test builds to verify expected instruction selection such as `vpabsw`, `vpaddb`, `vpsubusw`, `vpmulhuw`, `vpmaxsb`, and `vpcmp`.
- `_mm512_mulhrs_epi16` calls `vpmulhrsw`, whose extern declaration appears later in `avx512bw.rs` outside this requested range.
- `sources/rust/library/stdarch/crates/core_arch/src/x86/mod.rs` includes and re-exports this module for x86 targets. `sources/rust/library/stdarch/crates/core_arch/src/x86_64/avx512bw.rs` separately adds x86_64-only 64-bit mask conversion helpers.

## Risks And Invariants

- Lane type selection is an important invariant. Using signed vectors for unsigned min/max or comparison, or using an 8-bit mask width for a 16-bit 512-bit operation, would compile in some wrapper shapes but produce wrong masks or lane results.
- Mask width must match lane count: 512-bit `i16/u16` uses `__mmask32`, 512-bit `i8/u8` uses `__mmask64`, 256-bit word lanes use `__mmask16`, 256-bit byte lanes use `__mmask32`, 128-bit word lanes use `__mmask8`, and 128-bit byte lanes use `__mmask16`.
- Writemask and zeromask functions differ only in the inactive-lane source. Accidentally selecting zero for a writemask variant or `src` for a maskz variant would be a silent semantic regression.
- Immediate compare functions depend on the exact Intel predicate mapping for values 0-7. The `static_assert_uimm_bits!(IMM8, 3)` guard is part of the public compile-time contract and should remain aligned with `#[rustc_legacy_const_generics(...)]`.
- `_mm512_mulhi_epi16` uses signed 32-bit widening and arithmetic shift; `_mm512_mulhi_epu16` uses unsigned widening and logical shift. Mixing those implementations changes negative-lane behavior.
- Absolute value of the minimum signed lane follows the underlying two's-complement/wrapping intrinsic behavior, not mathematical unbounded absolute value. Tests and documentation should account for that edge case.
- Instruction assertion attributes are part of codegen validation. Rewriting a function to a semantically equivalent form can still break stdarch tests if LLVM no longer emits the asserted instruction.
- This chunk starts a very large module and ends mid-API. Local syntax or dependency analysis over only lines 1-4986 will report a dangling attribute/doc block at the end by design.

## Unresolved Cross-Chunk References

- The full definition of `_mm512_cmp_epi8_mask<const IMM8: i32>` starts at line 4989, just outside this chunk, followed by masked/narrower signed 8-bit immediate compare helpers.
- The declaration of `vpmulhrsw` used by `_mm512_mulhrs_epi16` is later in the same file around line 12769 and is outside this chunk.
- Tests for these intrinsics are not visible in lines 1-4986; only `assert_instr` annotations appear here.
- Later parts of `avx512bw.rs` likely use the imported `ptr` and define memory, shuffle, conversion, pack/unpack, load/store, and remaining AVX-512BW APIs not covered by this opening arithmetic/comparison slice.
- Feature gating and module export behavior also depend on surrounding files such as `x86/mod.rs`, `x86_64/mod.rs`, and target-specific cfg logic outside this chunk.
