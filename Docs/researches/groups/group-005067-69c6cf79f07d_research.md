## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlfp16-builtins.c`
- Purpose: regression test for AVX512VL+AVX512FP16 reduction intrinsics, proving CIR, CIR->LLVM, and legacy Clang codegen all lower `_mm{,256}_reduce_{add,mul,max,min}_ph` correctly for `_Float16` vectors.
- Key symbols/config: `__m128h` and `__m256h` inputs from `<immintrin.h>`; RUN lines require `-target-feature +avx512vl +avx512fp16`, `-ffreestanding`, and both C/C++ modes. Checks target `llvm.vector.reduce.fadd/fmul/fmax/fmin` with identity constants `-0.0` and `1.0`.
- Integration/risk/study notes: this is mainly a mapping test from frontend builtin wrappers to LLVM reduction intrinsics and CIR intrinsic calls. Important semantic detail is fast-math/flag behavior: `reassoc` is expected for add/mul and `nnan` for min/max in OGCG, so mismatched FMF propagation would break parity.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlvbmi2-builtins.c`
- Purpose: validates AVX512VLVBMI2 masked `compress` and `expand` builtins on 128-bit vectors, including mask-preserving and mask-zeroing variants for `epi8` and `epi16`.
- Key symbols/config: uses `__m128i`, `__mmask8`, `__mmask16`; RUN lines enable `+avx512vlvbmi2` and `-Wsign-conversion`. Core lowerings are `llvm.x86.avx512.mask.compress.*` and `llvm.x86.avx512.mask.expand.*`, with CIR bitcasts from scalar mask integers to `<N x i1>`-like vector masks.
- Integration/risk/study notes: zero-masked forms explicitly synthesize zero vectors before intrinsic calls, so the test also covers frontend expansion logic, not just direct builtin mapping. Main risk area is mask width/element width alignment and bitcast correctness across CIR/LLVM.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlvp2intersect-builtins.c`
- Purpose: checks VL forms of VP2INTERSECT for 128-bit and 256-bit integer vectors, ensuring mask outputs are extracted and stored correctly through CIR and LLVM.
- Key symbols/config: requires `+avx512vp2intersect +avx512vl`; tests `_mm{,256}_2intersect_epi{32,64}`. CIR declares anonymous record types for the pair of boolean vectors returned by the LLVM intrinsics `llvm.x86.avx512.vp2intersect.{d,q}.{128,256}`.
- Integration/risk/study notes: the interesting part is not the call itself but packing `<N x i1>` results into `__mmask8` storage. For narrower 64-bit element forms, CIR/LLVM use shuffles with zero vectors to widen 2- or 4-lane boolean vectors into 8-bit mask layout, which is an easy place for ABI mismatches.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vp2intersect-builtins.c`
- Purpose: same VP2INTERSECT coverage as the VL file, but for full-width AVX512 512-bit operations.
- Key symbols/config: requires `+avx512vp2intersect`; tests `_mm512_2intersect_epi32` and `_mm512_2intersect_epi64`. Result records are two mask vectors, then bitcast/stored to `__mmask16` or `__mmask8`.
- Integration/risk/study notes: compared with the VL file, no shuffle padding is needed because the result lane counts already match mask widths. This file is a cleaner reference for the intended intrinsic ABI before the extra packing logic in smaller-vector variants.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/bmi-builtins.c`
- Purpose: basic BMI lowering coverage for trailing-zero-count intrinsics.
- Key symbols/config: includes `<immintrin.h>` and tests `__tzcnt_u16`, `__tzcnt_u32`, and on `__x86_64__`, `__tzcnt_u64`. All map to `llvm.cttz.*` with the `is_zero_undef` flag set to `false`.
- Integration/risk/study notes: small file, but it establishes CIR parity for scalar builtin-to-intrinsic lowering and target-width specialization. The explicit `false` flag matters semantically; using `true` would change zero-input behavior.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/cmp-builtins.c`
- Purpose: broad AVX512BW/VL compare-mask lowering coverage for signed and unsigned integer element widths 8/16/32/64 across 128/256/512-bit vectors.
- Key symbols/config: requires `+avx512vl +avx512bw`; exercises `_mm{,256,512}_{mask_}cmp_epi*` and `_mm{,256,512}_{mask_}cmp_epu*` with immediate compare predicates, mostly `0` (equality), plus special constant cases like imm `3` and `7`.
- Integration/risk/study notes: most checks focus on `cir.vec.cmp`, bitcasts between mask integers and `<N x i1>`-style vectors, and shuffle-based widening/narrowing for 32/64-bit lane masks. The biggest study point is mask packing discipline: 4-lane and 2-lane compares are expanded to 8-bit masks via shuffle, then masked variants reverse that packing before `and`.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/keylocker.c`
- Purpose: extensive coverage for Key Locker and Wide Key Locker intrinsics, including AES encrypt/decrypt operations and key encoding helpers.
- Key symbols/config: RUN lines enable `+kl +widekl`; includes `<x86intrin.h>`. CIR defines several anonymous record layouts representing flag-plus-vector return bundles from intrinsics like `llvm.x86.aesenc256kl`, `llvm.x86.aesencwide256kl`, `llvm.x86.encodekey128`, and `llvm.x86.encodekey256`.
- Integration/risk/study notes: this file tests real frontend expansion logic: extract status flag, branch on success, conditionally zero output buffers, stride through array outputs, and return the flag/status code. It is the most ABI-sensitive file here because it combines tuple returns, pointer writes, alignment, and array indexing; any mismatch in record layout, success-bit handling, or pointer arithmetic would be visible.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/lzcnt-builtins.c`
- Purpose: scalar LZCNT lowering coverage for 16/32/64-bit variants and the `_lzcnt_u*` aliases.
- Key symbols/config: includes `<immintrin.h>`; tests `__lzcnt16`, `__lzcnt32`, `__lzcnt64`, `_lzcnt_u32`, `_lzcnt_u64`. All lower to `llvm.ctlz.*` with `is_zero_undef=false`.
- Integration/risk/study notes: this is the leading-zero counterpart to the BMI test. Useful study point is that multiple source-level spellings collapse to the same LLVM intrinsic family, so frontend builtin selection rather than LLVM lowering is the main thing under test.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/ms-x86-intrinsics.c`
- Purpose: validates MS-style x86 intrinsics and pragmas under `-fms-extensions`, covering 128-bit funnel shifts and `cpuid`/`cpuidex`.
- Key symbols/config: declares `__shiftleft128` and `__shiftright128`, then expects lowering to `llvm.fshl.i64` / `llvm.fshr.i64` after zero-extending the `unsigned char` shift amount. `#pragma intrinsic(__cpuid)` and `#pragma intrinsic(__cpuidex)` are exercised via `cir.cpuid` and LLVM inline asm with `"cpuid"`.
- Integration/risk/study notes: this file bridges language-mode features and codegen, not just builtin headers. The `cpuid` tests are important because they validate output tuple extraction and writes into either pointer or local array storage, and they implicitly depend on exact operand ordering for the inline-asm ABI.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/permd-builtins.c`
- Purpose: tests constant-immediate permutation builtins that lower to vector shuffles for 256-bit and 512-bit integer and double vectors.
- Key symbols/config: requires `+avx512vl`; covers `__builtin_ia32_permdi{256,512}` and `__builtin_ia32_permdf{256,512}`. Inputs are local GNU vector typedefs like `__v4di`, `__v8di`, `__v4df`, `__v8df`.
- Integration/risk/study notes: there are no target intrinsics here; correctness depends on frontend shuffle-mask synthesis from the immediate. This is a good compact reference for constant-lane permutation lowering in CIR.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/prefetchw-builtins.c`
- Purpose: verifies `_m_prefetchw` and `_m_prefetch` lowering to CIR prefetch ops and `llvm.prefetch`.
- Key symbols/config: includes `<x86intrin.h>`; RUN lines use `+sse`. `_m_prefetchw` checks write prefetch with locality 3; `_m_prefetch` checks read prefetch with locality 3.
- Integration/risk/study notes: the file is small but useful because it pins the mapping from x86 builtin spelling to generic prefetch parameters `(rw, locality, cache type)`. Any reversal of read/write encoding would be obvious here.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/rd-builtins.c`
- Purpose: tests performance-counter and timestamp-read builtins: `_rdpmc`, `__rdtsc`, and `__builtin_ia32_rdtscp`.
- Key symbols/config: includes `<x86intrin.h>`; checks `llvm.x86.rdpmc`, `llvm.x86.rdtsc`, and `llvm.x86.rdtscp`. `rdtscp` returns a record/tuple containing TSC and AUX data, which the test splits and stores.
- Integration/risk/study notes: this file mixes direct scalar-return intrinsics with tuple-return lowering. `rdtscp` is the interesting path because it validates result decomposition and side-effect storage to the caller-provided AUX pointer.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/rdrand-builtins.c`
- Purpose: covers RDRAND and RDSEED builtins for 16/32/64-bit outputs, including the special 32-bit-target handling for `_rdrand64_step`.
- Key symbols/config: RUN lines enable `+rdrnd +rdseed`; 64-bit and 32-bit triples are both tested. LLVM intrinsics return `{value, status}` tuples such as `llvm.x86.rdrand.16` and `llvm.x86.rdseed.64`.
- Integration/risk/study notes: the main ABI behavior is writing the generated value through the pointer argument and returning the status integer. The notable edge case is 32-bit `_rdrand64_step`, where the test expects two 32-bit intrinsic calls instead of a native 64-bit one.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sqrt-builtins.c`
- Purpose: tests x86-specific sqrt builtins for AVX512 vectors of half, float, and double.
- Key symbols/config: locally defines `__m512`, `__m512d`, and `__m512h`; OGCG run enables `+avx512f +avx512fp16`. Builtins `__builtin_ia32_sqrtph512`, `sqrtps512`, and `sqrtpd512` all lower to `cir.sqrt` and `llvm.sqrt` vector intrinsics.
- Integration/risk/study notes: this is a clean example where x86 builtin lowering canonicalizes directly to target-independent math IR. The immediate argument `4` is present at source level but irrelevant to the checked IR, so it is useful for spotting ignored/consumed builtin control operands.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sse-builtins.c`
- Purpose: regression coverage for a small SSE builtin set: MXCSR load/store, fences, prefetch, undefined vector creation, and `_mm_shuffle_ps`.
- Key symbols/config: requires `+sse`; uses `<immintrin.h>`. Core lowerings are `llvm.x86.sse.ldmxcsr`, `stmxcsr`, `sfence`, generic `llvm.prefetch`, zero-initialized `_mm_undefined_ps`, and shuffle-vector for `_mm_shuffle_ps`.
- Integration/risk/study notes: this file shows that some “undefined” intrinsics are currently expected to materialize zero values in CIR/LLVM checks. Study-wise, it mixes target-specific intrinsics with generic vector IR, illustrating where x86 semantics survive into LLVM and where they become plain shuffle/prefetch operations.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sse2-builtins.c`
- Purpose: SSE2 builtin coverage for undefined vectors, element extract, cache/fence ops, shuffles, and unsigned 32-bit multiplication in 64-bit lanes.
- Key symbols/config: requires `+sse2`; includes `_mm_extract_epi16`, `_mm_clflush`, `_mm_lfence`, `_mm_mfence`, `_mm_pause`, shuffle builtins, and `_mm_mul_epu32`. Checks rely on `extractelement`, `shufflevector`, fence intrinsics, and mask-and-multiply logic after bitcasting to `<2 x i64>`.
- Integration/risk/study notes: `_mm_mul_epu32` is the key study case because it is expanded rather than mapped to a single x86 intrinsic: bitcast, mask low 32 bits, then multiply 64-bit lanes. `_mm_extract_epi16` also documents that no pextrw-specific lowering is expected at this stage.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/sse41-builtins.c`
- Purpose: SSE4.1 vector builtin coverage for signed 32-bit lane multiplication and blend operations over integer, float, and double vectors.
- Key symbols/config: requires `+sse4.1`; tests `_mm_mul_epi32`, `_mm_blend_epi16`, `_mm_blend_pd`, and `_mm_blend_ps`. Lowerings are shift/ashr/mul expansion for `_mm_mul_epi32` and constant `shufflevector` masks for the blend intrinsics.
- Integration/risk/study notes: like the SSE2 multiply test, `_mm_mul_epi32` is decomposed into generic IR rather than a dedicated intrinsic, so sign-extension via shift pairs is central. The blend tests are simple but useful references for immediate-to-shuffle-mask translation.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/ssse3-builtins.c`
- Purpose: tests `_mm_alignr_epi8` with several immediates, covering normal cross-vector extraction, zero-fill behavior, and all-zero results.
- Key symbols/config: requires `+ssse3`; includes immediates `2`, `16`, `17`, and `32`. Lowerings are `cir.vec.shuffle` / `shufflevector`, sometimes against the second input, sometimes against `zeroinitializer`, and for `32` a direct zero vector.
- Integration/risk/study notes: this file is a compact truth table for alignr immediate semantics. The transition points at 16, 17, and 32 are the key study points because they flip between cross-input selection, zero-extended selection, and total zeroing.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/vec-set-builtins.c`
- Purpose: validates builtin vector element insertion helpers for multiple vector widths and element types.
- Key symbols/config: requires `+sse4.1 +avx`; defines local GNU vector typedefs from `__v4hi` through `__v4di`. All tests use `__builtin_ia32_vec_set_*` and check `cir.vec.insert` / LLVM `insertelement` with constant indices.
- Integration/risk/study notes: this is target-flavored syntax lowering to generic vector IR. The main value is breadth across element sizes and 128/256-bit shapes, making it a good reference for CIR vector-insert typing and index handling.
