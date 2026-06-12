# Chunk Research: chunk_3d5a05ceab67_0011

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 52878-60125

## Scope

This chunk is inside the `#[cfg(test)] mod tests` module for Rust `core_arch` x86 AVX-512F intrinsics. It contains test cases only; it does not define public intrinsics, types, target-feature wrappers, or LLVM intrinsic bindings. The chunk covers 611 `test_*` functions, with 322 gated by `#[simd_test(enable = "avx512f")]` and 289 gated by `#[simd_test(enable = "avx512f,avx512vl")]`.

The visible API surface is therefore the AVX-512F and AVX-512VL intrinsic test coverage exercised through imported `crate::core_arch::x86::*` functions, not production API definitions. Most tests construct vectors with `_mm*_set*` helpers, call one intrinsic under test, and compare against expected vectors or masks with `assert_eq_m*` helpers or scalar `assert_eq!`.

## Covered Intrinsic Families

### Masked loads and stores

The first full section tests unaligned and aligned load/store variants for 512-bit, 256-bit, and 128-bit integer and floating vectors:

- `_mm512_storeu_ps`, `_mm512_mask_load[u]_{epi32,epi64,ps,pd}`, `_mm512_maskz_load[u]_*`, `_mm512_mask_store[u]_*`.
- AVX-512VL forms such as `_mm256_mask_loadu_epi32`, `_mm256_maskz_load_pd`, `_mm_mask_storeu_ps`, and related aligned forms.
- Scalar masked load/store for `ss` and `sd`, including `_mm_mask_load_ss`, `_mm_maskz_load_sd`, `_mm_mask_store_ss`, and `_mm_mask_store_sd`.

These tests use `black_box` for load pointers, explicit `#[repr(align(...))]` structs for aligned accesses, and arrays initialized with sentinel values to verify masked lanes preserve source or memory contents.

### Vector construction, shifts, rotates, and permutations

The chunk tests vector construction and lane movement:

- `_mm512_setr_pd`, `_mm512_set_pd`, masked `_mm*_set1_epi32`.
- Immediate and variable rotates/shifts for 32-bit lanes: `rol`, `ror`, `slli`, `srli`, `rolv`, `rorv`, `sllv`, `srlv`, `sll`, `srl`, `sra`, `srav`, and `srai`, including masked and mask-zero forms.
- Permute/shuffle APIs for integer and float vectors: `_mm512_permute_ps`, `_mm512_permutevar_epi32`, `_mm512_permutexvar_{epi32,ps}`, `_mm512_permutex2var_{epi32,ps}`, `_mm512_mask2_permutex2var_*`, `_mm512_shuffle_{epi32,ps,i32x4,f32x4}`, and AVX-512VL 256/128-bit variants.
- Extract/insert and duplicate-lane operations: `_mm512_extractf32x4_ps`, `_mm512_extracti32x4_epi32`, `_mm512_insert{i32x4,f32x4}`, `_mm512_moveldup_ps`, `_mm512_movehdup_ps`, plus 256-bit masked variants.

The immediate-operand APIs are tested with Rust const generics such as `<_MM_PERM_AADD>`, `<0b00_00_11_11>`, and lane indexes like `<1>`.

### Casts, broadcasts, blends, unpacking, alignment, and bitwise operations

The middle section validates representation-preserving casts and lane replication:

- `_mm512_castps{128,256}_ps512`, `_mm512_zextps{128,256}_ps512`, `_mm512_castps512_ps{128,256}`, `_mm512_castps_pd`, and `_mm512_castps_si512`.
- Broadcasts from 128-bit or scalar lanes: `_mm512_broadcastd_epi32`, `_mm512_broadcastss_ps`, `_mm512_broadcast_i32x4`, `_mm512_broadcast_f32x4`, plus AVX-512VL masked forms.
- Mask blends for epi32 and ps lanes.
- Unpack high/low epi32 and ps, alignment with `_mm*_alignr_epi32`, and bitwise `_mm*_and_epi32`, `_mm512_and_si512`, `_mm*_or_epi32`, `_mm512_or_si512`, `_mm*_xor_epi32`, `_mm512_xor_si512`, and `_mm*_andnot_epi32`.

These tests emphasize mask merge behavior, mask-zero behavior, and lane ordering for `set`, `setr`, unpack, shuffle, and cast operations.

### Mask register and mask-producing operations

The chunk directly tests mask conversion and k-register-style operations:

- `_cvtmask16_u32`, `_cvtu32_mask16`, `_mm512_int2mask`, `_mm512_mask2int`, `_load_mask16`, and `_store_mask16`.
- `_mm512_kand`, `_kand_mask16`, `_mm512_kor`, `_kor_mask16`, `_mm512_kxor`, `_kxnor_mask16`, `_mm512_knot`, `_mm512_kandn`, `_mm512_kunpackb`, and `_mm512_kmov`.
- Mask condition tests `_kortest_mask16_u8`, `_kortestc_mask16_u8`, `_kortestz_mask16_u8`, `_mm512_kortestc`, and `_mm512_kortestz`.
- Mask shifts `_kshiftli_mask16` and `_kshiftri_mask16`, including boundary immediates 15, 16, and 17.
- Vector test-mask operations `_mm512_test_epi32_mask`, `_mm512_testn_epi32_mask`, and AVX-512VL 256/128-bit masked variants.

### Streaming, reductions, compress/expand, and conversion stores

The latter section covers memory and horizontal behavior:

- Non-temporal stores `_mm512_stream_ps`, `_mm512_stream_pd`, `_mm512_stream_si512` and stream load `_mm512_stream_load_si512`. The non-temporal store tests are `#[cfg_attr(miri, ignore)]` because inline assembly is not supported by Miri, and they call `_mm_sfence()` after the unsafe store.
- Reductions for 512-bit vectors: add, multiply, max, min, and/or over `epi32`, unsigned `epu32`, and `ps`, including masked forms.
- Compress/expand register operations and unaligned compress stores for epi32, epi64, ps, and pd across 512/256/128-bit widths.
- Unaligned and aligned load/store tests for epi32, `si512`, and ps.
- Narrowing store conversions from epi32 to epi16 or epi8: `_mm512_mask_cvtepi32_storeu_epi16`, signed saturation `_cvtsepi32`, unsigned saturation `_cvtusepi32`, and AVX-512VL 256/128-bit variants.

The conversion-store tests use `i32::MAX`, `i16::MAX`, `i8::MAX`, and `u{8,16}::MAX as i*` expectations to verify saturating behavior.

### Scalar floating-point AVX-512F tests

The visible tail moves into 128-bit scalar `ss` and `sd` AVX-512F operations:

- Masked move, add, subtract, multiply, divide for `ss` and `sd`.
- Masked max/min and sqrt for scalar single and double.
- Approximate reciprocal and reciprocal-square-root `rcp14`/`rsqrt14` for scalar single and double, including masked and mask-zero forms.
- `getexp` and `getmant` scalar variants, using constants such as `_MM_MANT_NORM_1_2` and `_MM_MANT_SIGN_SRC`.
- The start of `roundscale` scalar testing: `_mm_roundscale_ss` is complete, while `_mm_mask_roundscale_ss` is cut by the chunk boundary.

## Control Flow and State

There is no complex control flow in this chunk. Each test follows a direct arrange-act-assert pattern:

- Construct source vectors, scalar values, masks, and optional memory buffers.
- Invoke one intrinsic, often once with a zero mask and once with an all-lanes or partial mask.
- Compare the result with an expected vector, scalar mask, or memory array.

State is local to each test. The chunk uses stack arrays and local aligned structs for memory tests, local `__mmask8`/`__mmask16` values for mask tests, and temporary vectors for lane operations. Unsafe blocks appear in pointer-based loads/stores, stream operations, mask load/store helpers, and conversion stores; they are localized around the intrinsic call. Non-temporal store tests modify aligned stack memory and use `_mm_sfence()` before reading it back.

## Dependencies

- The enclosing test module and imports are outside this chunk: `stdarch_test::simd_test`, `crate::core_arch::x86::*`, `crate::hint::black_box`, and `crate::mem`.
- Assertion helpers such as `assert_eq_m512`, `assert_eq_m512i`, `assert_eq_m512d`, `assert_eq_m256`, `assert_eq_m256i`, `assert_eq_m128`, `assert_eq_m128i`, and `assert_eq_m128d` are defined elsewhere in the test module or shared test support.
- Element extraction helpers used by stream tests, such as `get_m512`, `get_m512d`, and `get_m512i`, are defined outside this line range.
- The production intrinsic implementations, target-feature annotations, const-generic immediate validation, and LLVM intrinsic bindings live earlier in `avx512f.rs`.
- Running these tests depends on the `stdarch_test` harness selecting hardware/emulator support for `avx512f` and, for VL tests, `avx512vl`.

## Risks

- Mask lane ordering is easy to regress. The tests use different mask widths and lane counts for 512/256/128-bit forms, and expected vectors rely on the exact interaction between `_mm*_set` ordering, `_mm*_setr` ordering, and mask bit numbering.
- Pointer and alignment tests rely on local alignment wrappers. Changing aligned load/store tests without preserving `#[repr(align(64))]` or the correct pointer cast can introduce undefined behavior or test the wrong intrinsic contract.
- Several tests exercise unsafe memory writes into vector temporaries through casts such as `&mut r as *mut _ as *mut i16` or `*mut i8`. These are intended test idioms, but they are sensitive to destination size and mask width.
- Streaming store tests have runtime/environment sensitivity: they require AVX-512F, use non-temporal stores, need the explicit fence, and are ignored under Miri.
- Floating-point approximation tests for `rcp14`, `rsqrt14`, `getexp`, `getmant`, and scalar min/max use simple exact values. They are useful smoke tests but do not cover NaNs, signed zero, denormals, rounding modes, or exception behavior.
- A likely copy/paste hazard is visible in `test_mm512_mask_reduce_or_epi32`, which calls `_mm512_mask_reduce_and_epi32` while the test name suggests `_mm512_mask_reduce_or_epi32`. This may be intentional legacy coverage or an existing bug outside this worker's scope; the chunk report records it but does not modify code.

## Unresolved Cross-Chunk References

- The line range starts immediately after most of `test_mm512_loadu_ps`; only the closing boundary context is visible before the first full test, `test_mm512_storeu_ps`.
- The enclosing `#[cfg(test)] mod tests` declaration, imports, and helper definitions are before line 52878.
- Public intrinsic definitions and target-feature contracts for all tested APIs are outside this chunk, earlier in `avx512f.rs`.
- The range ends mid-test inside `test_mm_mask_roundscale_ss`; its second expected value, final assertion, closing brace, subsequent `test_mm_maskz_roundscale_ss`, and scalar double `roundscale` tests continue after line 60125.
- Broader per-file conclusions, checklist state, and any final merged report are intentionally outside this worker chunk.
