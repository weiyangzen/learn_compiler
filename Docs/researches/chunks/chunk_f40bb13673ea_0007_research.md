# Chunk Research: chunk_f40bb13673ea_0007

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 30506-35614

## Scope

This chunk is a large public-intrinsics section of the AVX-512F x86 core-arch implementation. It begins inside the documentation for `_kortestc_mask16_u8`, after the earlier `_kortest_mask16_u8` helper, and continues through mask operations, vector test operations, non-temporal memory operations, constructors and broadcasts, floating-point and integer comparisons, reductions, undefined-value helpers, unaligned 32-bit loads, and the first part of masked 32-bit-to-16/8-bit narrowing stores.

The range is mostly `pub` Rust intrinsic wrappers with `#[target_feature]`, `#[stable]`, `#[rustc_const_unstable]`, and `#[cfg_attr(test, assert_instr(...))]` metadata. Most functions are thin wrappers over portable SIMD operations, architecture-specific LLVM/codegen intrinsics, inline assembly, or helper intrinsics defined elsewhere in the same module.

## APIs Defined

Mask and `kortest` APIs:

- `_kortestc_mask16_u8`, `_kortestz_mask16_u8`, `_kshiftli_mask16`, `_kshiftri_mask16`, `_load_mask16`, `_store_mask16`.
- `_mm512_kmov`, `_mm512_int2mask`, `_mm512_mask2int`, `_mm512_kunpackb`, `_mm512_kortestc`, `_mm512_kortestz`.
- These operate on `__mmask16` values using plain integer operations, helper `_kor_mask16`, or raw pointer loads/stores.

Vector test APIs:

- `_mm512/_mm256/_mm_test_epi32_mask` and masked variants.
- `_mm512/_mm256/_mm_test_epi64_mask` and masked variants.
- `_mm512/_mm256/_mm_testn_epi32_mask` and masked variants.
- `_mm512/_mm256/_mm_testn_epi64_mask` and masked variants.
- The 512-bit forms require `avx512f`; 256-bit and 128-bit forms require `avx512f,avx512vl`.

Memory and constructor APIs:

- Non-temporal stores and load: `_mm512_stream_ps`, `_mm512_stream_pd`, `_mm512_stream_si512`, `_mm512_stream_load_si512`.
- Constructors and broadcasts: `_mm512_set_ps`, `_mm512_setr_ps`, `_mm512_set1_pd`, `_mm512_set1_ps`, `_mm512_set_epi32`, `_mm512_set1_epi8`, `_mm512_set1_epi16`, `_mm512_set1_epi32`, `_mm512_set1_epi64`, `_mm512_set4_epi64`, `_mm512_setr4_epi64`.
- Masked and zero-masked broadcasts exist for 32-bit and 64-bit integer elements at 512/256/128-bit widths.

Floating-point comparison APIs:

- Named 512-bit `ps`/`pd` wrappers for less-than, not-less-than, less-or-equal, not-less-or-equal, equal, not-equal, ordered, and unordered predicates.
- Generic immediate-controlled compare forms for 512/256/128-bit packed `ps` and `pd`.
- Round/SAE compare forms for 512-bit packed `ps`/`pd`.
- Scalar compare forms for low `ss` and `sd`, including round/SAE variants.
- These are non-`const fn` because they call backend compare intrinsics such as `vcmpps`, `vcmppd`, `vcmpss`, and `vcmpsd`.

Integer comparison APIs:

- Unsigned 32-bit, signed 32-bit, unsigned 64-bit, and signed 64-bit comparisons at 512/256/128-bit widths.
- For each family the chunk exposes named predicates for `<`, `>`, `<=`, `>=`, `==`, `!=`, plus generic immediate-controlled `_cmp_*_mask` and masked `_mask_cmp_*_mask` forms.
- Immediate-controlled integer compares use `_MM_CMPINT_ENUM` const generics and `static_assert_uimm_bits!(IMM3, 3)`.

Reduction, undefined, load, and conversion-store APIs:

- Integer and floating reductions for add, multiply, min, max, bitwise AND, and bitwise OR over 512-bit vectors, including masked variants.
- Undefined helpers `_mm512_undefined_pd`, `_mm512_undefined_ps`, `_mm512_undefined_epi32`, and `_mm512_undefined`, which return a valid zeroed value rather than uninitialized memory.
- Unaligned 32-bit loads `_mm512_loadu_epi32`, `_mm256_loadu_epi32`, and `_mm_loadu_epi32`.
- Masked narrowing stores from `i32` lanes to `i16` or `i8`: truncating, signed-saturating, and unsigned-saturating variants for 512/256/128-bit inputs. The chunk ends at the attributes for `_mm_mask_cvtsepi32_storeu_epi8`; its body is just outside the requested range.

## Control Flow

The functions are almost all straight-line wrappers. Named compare helpers forward to generic compare helpers with Intel predicate constants such as `_CMP_LT_OS`, `_CMP_NEQ_UQ`, `_CMP_ORD_Q`, and `_CMP_UNORD_Q`. Masked wrappers usually pass the input mask to a generic helper or combine a computed comparison result with `simd_select_bitmask`.

Vector test functions compute `a & b`, compare the result with an all-zero vector, and return the comparison bitmask. `test` uses nonzero checks; `testn` uses zero checks. Masked variants pass the writemask into the compare helper.

Generic integer comparison functions branch only through compile-time `match IMM3` dispatch. Cases map immediate values to equality, less-than, less-or-equal, false, not-equal, greater-or-equal, greater-than, and true/all-ones behavior. Masked generic forms build a vector mask from the writemask and AND the selected comparison with it.

Floating-point generic comparison functions validate immediate/SAE constants, convert Rust wrapper types to SIMD lane vectors, call the appropriate backend intrinsic, and cast the resulting signed mask to the public unsigned mask type.

Reduction functions either call `simd_reduce_*` directly or manually reduce floating vectors with shuffles and smaller-width SSE helpers. Masked reductions first replace inactive lanes with the operation identity: zero for add/or/max unsigned, one for multiply, min/max sentinels for min/max, and all-ones for bitwise AND.

Memory operations are direct side effects. Stream store/load wrappers use inline `asm!` with `vmovnt*` mnemonics. Unaligned loads use `ptr::read_unaligned`. Narrowing stores delegate to helper routines such as `vpmovdwmem*`, `vpmovsdwmem*`, `vpmovusdwmem*`, `vpmovdbmem*`, and `vpmovsdbmem*`.

## State And Data Effects

The pure mask, constructor, comparison, and reduction APIs do not mutate module state. They return scalar masks, scalar reductions, or vector wrapper values.

Unsafe memory functions have caller-visible state effects:

- `_load_mask16` and `_store_mask16` dereference raw mask pointers.
- `_mm512_stream_ps`, `_mm512_stream_pd`, and `_mm512_stream_si512` write 64 bytes using non-temporal stores and require the documented alignment constraints from their intrinsic contracts.
- `_mm512_stream_load_si512` reads a 64-byte SIMD value using a streaming load instruction.
- `_mm512/_mm256/_mm_loadu_epi32` read unaligned 64/32/16-byte vector payloads from `*const i32`.
- Masked narrowing stores write only active lanes selected by their `__mmask16` or `__mmask8` masks, through helper functions outside this chunk.

Const-evaluable wrappers are marked with `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]` when their implementation can be expressed through const-compatible integer/SIMD operations or raw pointer reads/writes. Floating comparison wrappers and inline-assembly memory operations are not const.

## Dependencies

Type and helper dependencies visible in this chunk include:

- Public architecture wrapper types and masks: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask8`, and `__mmask16`.
- Portable SIMD vector aliases and methods: `i8x64`, `i16x32`, `i32x16`, `i64x8`, `u32x16`, `u64x8`, `f32x16`, `f64x8`, narrower `x8/x4/x2` variants, `ZERO`, `splat`, and wrapper conversion methods such as `as_i32x16`.
- SIMD operations and macros: `simd_eq`, `simd_ne`, `simd_lt`, `simd_le`, `simd_gt`, `simd_ge`, `simd_and`, `simd_bitmask`, `simd_select_bitmask`, `simd_reduce_add`, `simd_reduce_mul`, `simd_reduce_min`, `simd_reduce_max`, `simd_reduce_and`, `simd_reduce_or`, and `simd_shuffle!`.
- Immediate-validation macros: `static_assert_uimm_bits!` and `static_assert_mantissas_sae!`.
- Backend compare and conversion-store helpers: `vcmpps*`, `vcmppd*`, `vcmpss`, `vcmpsd`, and `vpmov*mem*` routines.
- Existing intrinsics from other parts of this module: `_mm512_and_epi32`, `_mm512_and_epi64`, `_mm256_and_si256`, `_mm_and_si128`, zero constructors, smaller-width min/max helpers, mask move helpers, and integer compare helpers reused by the vector test functions.
- Standard/core facilities: `transmute`, `mem::zeroed`, `ptr::read_unaligned`, and `crate::arch::asm!`.

The `#[target_feature]` annotations are part of the API contract. Several 128-bit and 256-bit AVX-512VL forms require both `avx512f` and `avx512vl`, while most 512-bit forms require only `avx512f`.

## Risks And Invariants

- This chunk starts and ends on source boundaries that are not complete semantic sections. The opening doc comment begins before line 30506, and the final visible lines are only attributes for a function whose signature/body are after line 35614.
- Intrinsic names, signatures, `target_feature` sets, const-generic ordering, and mask widths must match Intel/stdarch contracts. A mismatch can compile but expose the wrong ABI or runtime CPU-feature requirement.
- Const generic immediates are validated by macro assertions. Removing or weakening those checks would allow invalid compare predicates or SAE values to reach backend intrinsics.
- Masked operations rely on consistent lane-to-bit ordering in `simd_bitmask` and `simd_select_bitmask`. Any change in vector type or lane width can silently invert or shift mask semantics.
- Reduction masked variants rely on correct identity or sentinel fill values for inactive lanes. For example, min reductions use max sentinels, max reductions use min/zero sentinels, multiplication uses one, and bitwise AND uses all ones.
- Floating max/min reductions use scalar/vector helper semantics rather than `simd_reduce_max/min`; NaN and signed-zero behavior must remain compatible with the Intel intrinsic contract.
- Inline assembly memory operations and raw pointer reads/stores are unsafe. Alignment, validity, aliasing, and sufficient object size are caller obligations.
- Comments such as `should be vmovdqu32` and several `assert_instr(vcmp)` comments show places where generated instruction mnemonics may differ from the Intel mnemonic spelling while preserving behavior; instruction-assert tests may be sensitive to codegen changes.
- `_mm512_undefined*` functions intentionally return `mem::zeroed()` despite "undefined" naming. Treating them as true uninitialized values would be unsound in Rust.
- Several docs in the reduction area appear copy-pasted with inaccurate wording, such as masked min docs saying "by maximum" and one masked AND doc saying "by addition"; the implementations are more authoritative than the prose in this chunk.

## Unresolved Cross-Chunk References

- `_kortest_mask16_u8`, `_mm512_kxnor`, `_kor_mask16`, `_mm512_knot`, and `_mm512_kxor` are immediately before this range and establish part of the surrounding mask-operation section.
- The body of `_mm_mask_cvtsepi32_storeu_epi8` and subsequent unsigned-saturating 32-to-8 store variants begin after line 35614.
- Helper functions for narrowing stores (`vpmovdwmem*`, `vpmovsdwmem*`, `vpmovusdwmem*`, `vpmovdbmem*`, `vpmovsdbmem*`) are referenced but not defined in this chunk.
- The definitions/imports for SIMD vector aliases, wrapper types, predicate constants, compare backend intrinsics, assertion macros, `transmute`, `mem`, and `ptr` are outside this requested range.
- Several functions call intrinsics defined earlier or later in `avx512f.rs` or neighboring x86 modules, including zero constructors, bitwise AND helpers, mask move helpers, SSE min/max helpers, and compare helpers reused by vector tests.
- Test coverage and instruction assertions are only represented as attributes here; the actual test harness and `assert_instr` macro behavior are outside the chunk.
