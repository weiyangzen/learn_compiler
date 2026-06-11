## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlvbmi2-builtins.c`
Purpose: large CodeGen coverage for AVX512VL+VBMI2 128/256-bit intrinsics, checking both LLVM IR lowering and `constexpr` folding for compress/expand, masked load/store, and bit-lane shift-double families.  
Key symbols/config: dense `test_*` wrappers around `_mm*`/`_mm256*` intrinsics; `RUN:` lines exercise C/C++, 32/64-bit Darwin, and the experimental constant interpreter; `TEST_CONSTEXPR(...)` validates compile-time semantics via helper matchers.  
Dependencies/integration: depends on `<immintrin.h>` for intrinsics and `builtin_test_helpers.h` for vector equality predicates; verifies lowering to `llvm.x86.avx512.mask.compress/expand.*`, generic `llvm.masked.*load/compressstore`, and `llvm.fshl`/`llvm.fshr`.  
Risks/study notes: this file is the behavioral oracle for many immediate and per-lane variants, so wrong intrinsic headers, bad mask lowering, or constant-eval drift will break many checks at once; note the distinction between masked passthrough, mask-zero, and unmasked forms.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlvnni-builtins.c`
Purpose: verifies AVX512VNNI dot-product intrinsics when used through AVX512VL 128/256-bit forms.  
Key symbols/config: wrappers for `_mm{,256}_{mask,maskz,}dpbusd/dpbusds/dpwssd/dpwssds_epi32`; `RUN:` lines cover C/C++ and i386/x86_64 Darwin with `+avx512vnni +avx512vl`.  
Dependencies/integration: uses `<immintrin.h>` only; checks lowering to `llvm.x86.avx512.vpdpbusd.*`, `vpdpbusds.*`, `vpdpwssd.*`, `vpdpwssds.*` plus mask `select`s.  
Risks/study notes: no `constexpr` coverage here, only IR mapping; useful contrast with plain AVXVNNI tests because these paths require AVX512 mask semantics even at 128/256 widths.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vlvp2intersect-builtins.c`
Purpose: checks AVX512VP2INTERSECT lowering for VL-width 128/256-bit forms.  
Key symbols/config: four `test_mm{,256}_2intersect_epi{32,64}` functions writing result masks through pointer out-params; `RUN:` lines use unknown triples and `+avx512vp2intersect +avx512vl`.  
Dependencies/integration: `<immintrin.h>` only; expected IR is a tuple result from `llvm.x86.avx512.vp2intersect.{d,q}.{128,256}` followed by `extractvalue`.  
Risks/study notes: this validates ABI shape for dual-mask returns as much as instruction selection; failures may come from header signatures or from struct/aggregate lowering, not just builtin mapping.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vnni-builtins.c`
Purpose: full-width AVX512VNNI CodeGen test for 512-bit dot-product intrinsics.  
Key symbols/config: `_mm512_{mask,maskz,}dpbusd/dpbusds/dpwssd/dpwssds_epi32` wrappers; `RUN:` lines enable only `+avx512vnni`.  
Dependencies/integration: `<immintrin.h>`; checks 512-bit LLVM intrinsics and mask `select` generation.  
Risks/study notes: complements the VL file by ensuring the base 512-bit feature path works without AVX512VL; there is no compile-time evaluation coverage.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vp2intersect-builtins.c`
Purpose: verifies 512-bit VP2INTERSECT intrinsics.  
Key symbols/config: `_mm512_2intersect_epi32` and `_mm512_2intersect_epi64` wrappers with mask pointer outputs; `RUN:` lines cover C/C++ and i386/x86_64 unknown targets with `+avx512vp2intersect`.  
Dependencies/integration: `<immintrin.h>`; checks tuple-return intrinsics `llvm.x86.avx512.vp2intersect.{d,q}.512`.  
Risks/study notes: this is mainly a lowering/ABI smoke test; the out-mask element widths differ (`__mmask16` for dwords, `__mmask8` for qwords), which is easy to regress in headers.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vpopcntdq-builtins.c`
Purpose: tests AVX512VPOPCNTDQ 512-bit popcount intrinsics, including masked forms and constant evaluation.  
Key symbols/config: `_mm512_{mask,maskz,}popcnt_epi{32,64}` wrappers; `TEST_CONSTEXPR` uses signed test vectors to pin bitcount semantics; `RUN:` lines also cover `-fexperimental-new-constant-interpreter`.  
Dependencies/integration: `<immintrin.h>` plus `builtin_test_helpers.h`; IR should use `llvm.ctpop.v16i32` / `v8i64` with `select` for masked variants.  
Risks/study notes: good reference for how signed integer lanes are treated as raw bit patterns for popcount; constant-interpreter parity is explicitly required.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vpopcntdqvl-builtins.c`
Purpose: same popcount validation as above, but for AVX512VL 128/256-bit forms.  
Key symbols/config: `_mm*` and `_mm256*` `popcnt_epi{32,64}` wrappers plus masked variants; exhaustive `TEST_CONSTEXPR` coverage across lane sizes; `RUN:` lines enable `+avx512vpopcntdq +avx512vl`.  
Dependencies/integration: relies on helper matchers for exact lane results; checks `llvm.ctpop` vector widths `v2i64`, `v4i64`, `v4i32`, `v8i32`.  
Risks/study notes: confirms that VL forms are modeled via generic ctpop rather than target-specific custom intrinsics; useful for debugging header constexpr annotations.

## `sources/llvm-project/clang/test/CodeGen/X86/avxifma-builtins.c`
Purpose: CodeGen and `constexpr` coverage for AVX-IFMA 52-bit multiply-add intrinsics in 128/256-bit forms, including `_avx_` aliases.  
Key symbols/config: wrappers for `_mm{,256}_madd52{hi,lo}_epu64` and `_mm{,256}_madd52{hi,lo}_avx_epu64`; many `TEST_CONSTEXPR` cases target high-half vs low-half accumulation and 52-bit masking behavior.  
Dependencies/integration: `<immintrin.h>` and `builtin_test_helpers.h`; checks lowering to `llvm.x86.avx512.vpmadd52{h,l}.uq.{128,256}` despite AVX branding.  
Risks/study notes: the tests encode subtle semantic facts: only low 52 bits participate, hi/lo accumulate into the destination, and the `_avx_` names are aliases to the same backend intrinsics.

## `sources/llvm-project/clang/test/CodeGen/X86/avxneconvert-builtins.c`
Purpose: verifies AVXNECONVERT broadcast and narrow/expand conversion intrinsics between BF16/half and FP32.  
Key symbols/config: wrappers for `_mm{,256}_bcstnebf16_ps`, `_bcstnesh_ps`, `_cvtnee*`, `_cvtneo*`, and `_cvtneps_avx_pbh`; `RUN:` lines require `+avx2 +avxneconvert` and disable a GNU statement-expression warning.  
Dependencies/integration: `<immintrin.h>` and `<stddef.h>`; checks dedicated LLVM intrinsics such as `llvm.x86.vbcstnebf162ps128` and `llvm.x86.vcvtneps2bf16*`.  
Risks/study notes: this file is useful for understanding the “even/odd” lane split APIs (`nee`/`neo`) and that some conversions take pointers to opaque BF16/half vector wrapper types rather than value operands.

## `sources/llvm-project/clang/test/CodeGen/X86/avxvnni-builtins.c`
Purpose: verifies AVXVNNI non-AVX512 entry points, including legacy and `_avx_`-suffixed aliases.  
Key symbols/config: wrappers for 128/256-bit `_mm{,256}_dpbusd/dpbusds/dpwssd/dpwssds_epi32` and `_avx_` forms; `RUN:` lines enable `+avxvnni`.  
Dependencies/integration: `<immintrin.h>` only; all variants still lower to the same `llvm.x86.avx512.vpdp*` 128/256 intrinsics.  
Risks/study notes: the interesting integration fact is that frontend feature gating and naming differ, but backend IR nodes are shared with AVX512VL/VNNI lowering.

## `sources/llvm-project/clang/test/CodeGen/X86/avxvnniint16-builtins.c`
Purpose: tests AVXVNNIINT16/AVX10.2 dot-product intrinsics over 16-bit lanes.  
Key symbols/config: wrappers for signed/unsigned and saturating/non-saturating combinations `_dpwsud`, `_dpwsuds`, `_dpwusd`, `_dpwusds`, `_dpwuud`, `_dpwuuds` in 128/256-bit forms; `RUN:` lines also accept `+avx10.2` as an alternate enable path.  
Dependencies/integration: `<immintrin.h>` only; expected lowering uses `llvm.x86.avx2.vpdp*` 128/256 intrinsics.  
Risks/study notes: this test is mostly about feature plumbing and builtin naming matrix; sharing AVX2-namespaced LLVM intrinsics is easy to miss.

## `sources/llvm-project/clang/test/CodeGen/X86/avxvnniint8-builtins.c`
Purpose: analogous AVXVNNIINT8/AVX10.2 coverage for 8-bit dot-product families.  
Key symbols/config: wrappers for `_dpbssd`, `_dpbssds`, `_dpbsud`, `_dpbsuds`, `_dpbuud`, `_dpbuuds` in 128/256-bit widths; `RUN:` lines exercise both direct feature and `+avx10.2`.  
Dependencies/integration: `<immintrin.h>`; checks `llvm.x86.avx2.vpdp*` byte-dot intrinsics.  
Risks/study notes: no masks or constexpr here; main value is ensuring all signedness/saturation combinations are declared and lower correctly.

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat-abi.c`
Purpose: ABI test for how small structs containing `__bf16` are returned on x86_64 Linux.  
Key symbols/config: a progression of struct shapes (`bfloat1` through `bfloat5`, mixed float/bfloat layouts) with simple constructors; `CHECK` lines assert exact LLVM return types such as `bfloat`, `<2 x bfloat>`, `<4 x half>`, or mixed aggregates.  
Dependencies/integration: no includes; this is pure frontend ABI lowering.  
Risks/study notes: the surprising cases are mixed `float`/`__bf16` layouts lowering via `<4 x half>` or `{ <4 x half>, bfloat }`; these tests are ABI-contract critical and not about execution semantics.

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat-half-abi.c`
Purpose: duplicate ABI coverage for the same small `__bf16` struct-return cases.  
Key symbols/config: content matches `bfloat-abi.c` line-for-line.  
Dependencies/integration: same as above; likely kept to pin behavior across related test naming/history.  
Risks/study notes: because it is effectively duplicated, any ABI update must keep both files synchronized or remove redundancy deliberately.

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat-mangle.cpp`
Purpose: validates C++ name mangling for `__bf16` on Itanium and MSVC ABIs.  
Key symbols/config: single `foo(__bf16)` definition; `CHECK` prefixes compare Linux `_Z3fooDF16b` vs MSVC `?foo@@YAXU__bf16@__clang@@@Z`.  
Dependencies/integration: no headers; purely frontend mangling and IR symbol naming.  
Risks/study notes: narrow but important ABI surface; regressions here break linking across translation units rather than code generation.

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat16-convert-half.c`
Purpose: checks scalar cast lowering between `__bf16` and `_Float16`.  
Key symbols/config: `test_convert_from_bf16_to_fp16` and inverse function; `RUN:` pipeline sends IR through `opt -passes=mem2reg`.  
Dependencies/integration: no headers; expected implementation is always `fpext` to `float` then `fptrunc` to destination type.  
Risks/study notes: this encodes that direct bf16<->half conversion is modeled via FP32, which matters for semantics and optimization expectations.

## `sources/llvm-project/clang/test/CodeGen/X86/bfloat16.cpp`
Purpose: compares native bf16 arithmetic lowering with fallback promotion when `+fullbf16` is absent.  
Key symbols/config: `test_scalar` and `test_vector` over `__bf16` and `v8bfloat16`; dual `CHECK`/`CHECK-NBF16` prefixes distinguish direct `fadd/fsub/fmul/fdiv` on bf16 from `fpext` to float + `fptrunc` back.  
Dependencies/integration: no headers; `RUN:` lines toggle only the target feature.  
Risks/study notes: high-value test for target-feature-dependent semantic lowering; vector and scalar paths are both covered, so regressions can come from either Sema type support or IR generation.

## `sources/llvm-project/clang/test/CodeGen/X86/bitscan-builtins.c`
Purpose: validates lowering and `constexpr` behavior for bit-scan builtins and MS-compatible spellings.  
Key symbols/config: wrappers for `_bit_scan_forward/reverse`, `__bsfd/__bsfq/__bsrd/__bsrq`; `TEST_CONSTEXPR` covers nonzero inputs; `RUN:` lines include MS compatibility modes and the experimental constant interpreter.  
Dependencies/integration: `<x86intrin.h>` plus `builtin_test_helpers.h`; lowering uses `llvm.cttz` or `llvm.ctlz` with arithmetic to convert count-leading-zero into reverse-bit index.  
Risks/study notes: these builtins are undefined on zero in hardware terms, but this file only tests nonzero constexpr inputs; the `-no-enable-noundef-analysis` flag avoids unrelated IR attribute churn.

## `sources/llvm-project/clang/test/CodeGen/X86/bmi-builtins.c`
Purpose: broad BMI1 lowering/constexpr coverage across AMD-style `__foo` and Intel-style `_foo` interfaces, plus TZCNT compatibility paths.  
Key symbols/config: tests `_tzcnt`, `andn`, `bextr`, `blsi`, `blsmsk`, `blsr` for 16/32/64-bit forms; `TEST_TZCNT` gates a Windows/MSVC path where only TZCNT checks run; many `static_assert` arrays validate constant folding.  
Dependencies/integration: `<immintrin.h>`; IR uses generic arithmetic/bitwise ops for some intrinsics and target intrinsics `llvm.x86.bmi.bextr.{32,64}` for extract.  
Risks/study notes: important nuance is that Intel `_bextr_u32/u64` packs start/len from separate immediates, while AMD-style `__bextr_*` takes a combined control operand; tests also encode TZCNT’s zero-input result width behavior.

## `sources/llvm-project/clang/test/CodeGen/X86/bmi2-builtins.c`
Purpose: BMI2 CodeGen and constexpr coverage for zero-high bits, parallel deposit/extract, and MULX.  
Key symbols/config: wrappers for `_bzhi`, `_pdep`, `_pext`, `_mulx`; 32-bit `_mulx_u32` only on i386 and `_mulx_u64` only on x86_64; many compile-time assertions validate semantics.  
Dependencies/integration: `<immintrin.h>` only; checks target intrinsics `llvm.x86.bmi.{bzhi,pdep,pext}.{32,64}` and plain wide `mul` IR for MULX.  
Risks/study notes: MULX is modeled as ordinary widened multiply plus explicit high-part extraction, so backend legality matters later; constexpr cases also document masking of shift counts in `bzhi`.

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-clflushopt.c`
Purpose: smoke test for `_mm_clflushopt`.  
Key symbols/config: single wrapper `test_mm_clflushopt`; `RUN:` requires `+clflushopt`.  
Dependencies/integration: `<immintrin.h>`; expected IR is `llvm.x86.clflushopt`.  
Risks/study notes: minimal coverage, only presence and lowering.

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-clwb.c`
Purpose: smoke test for `_mm_clwb`.  
Key symbols/config: one wrapper and a single `RUN:` with `+clwb`.  
Dependencies/integration: `<immintrin.h>`; checks `llvm.x86.clwb`.  
Risks/study notes: another one-intrinsic plumbing test.

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-clzero.c`
Purpose: smoke test for `_mm_clzero`.  
Key symbols/config: single wrapper `test_mm_clzero`; `RUN:` enables `+clzero`.  
Dependencies/integration: `<x86intrin.h>`; checks `llvm.x86.clzero`.  
Risks/study notes: validates header exposure through `x86intrin.h` rather than `immintrin.h`.

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-movdir.c`
Purpose: tests MOVDIRI/MOVDIR64B intrinsics.  
Key symbols/config: wrappers for `_directstoreu_u32`, `_directstoreu_u64` (x86_64 only), and `_movdir64b`; file also checks intrinsic declarations.  
Dependencies/integration: `<immintrin.h>` and `<stdint.h>`; IR uses `llvm.x86.directstore32/64` and `llvm.x86.movdir64b`.  
Risks/study notes: this covers both frontend lowering and the exact intrinsic prototypes, which matters for pointer/address-space handling.

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-wbinvd.c`
Purpose: smoke test for cache write-back/invalidate builtin `_wbinvd`.  
Key symbols/config: single wrapper with x86_64 and i386 `RUN:` lines.  
Dependencies/integration: `<x86intrin.h>`; lowers to `llvm.x86.wbinvd()`.  
Risks/study notes: zero-operand privileged-style intrinsic, so the test is purely about builtin exposure and IR emission.

## `sources/llvm-project/clang/test/CodeGen/X86/builtin-wbnoinvd.c`
Purpose: smoke test for `_wbnoinvd`.  
Key symbols/config: one wrapper gated by `+wbnoinvd`.  
Dependencies/integration: `<immintrin.h>`; checks `llvm.x86.wbnoinvd()`.  
Risks/study notes: minimal feature-enable test.

## `sources/llvm-project/clang/test/CodeGen/X86/builtin_test_helpers.h`
Purpose: shared constexpr assertion utilities for intrinsic tests.  
Key symbols/config: many `match_*` functions reinterpret vector types (`__m64` through `__m512*`) into builtin vector aliases and compare lane-by-lane; floating comparisons use `__builtin_bit_cast` to avoid FP equality issues; `TEST_CONSTEXPR` becomes `static_assert` only in C++11+.  
Dependencies/integration: includes `<immintrin.h>`; used heavily by popcnt, AVX-IFMA, VBMI2, bitscan, and other constexpr-enabled tests.  
Risks/study notes: helper coverage is exhaustive but manual, so lane-order mistakes here would invalidate many tests; note the `__SSE2__` guards around half-precision matcher helpers.

## `sources/llvm-project/clang/test/CodeGen/X86/cet-builtins.c`
Purpose: CodeGen coverage for CET shadow-stack intrinsics across 32-bit and 64-bit targets.  
Key symbols/config: wrappers for `_incssp{d,q}`, `_inc_ssp`, `_rdssp{d,q}`, `_get_ssp`, `_saveprevssp`, `_rstorssp`, `_wrss{d,q}`, `_wruss{d,q}`, `_setssbsy`, `_clrssbsy`; `CHECK` prefixes split i386 and x86_64 behavior.  
Dependencies/integration: `<immintrin.h>`; lowers to numerous `llvm.x86.*` CET intrinsics.  
Risks/study notes: useful for understanding polymorphic frontend APIs like `_inc_ssp` and `_get_ssp`, whose lowering changes with target word size.

## `sources/llvm-project/clang/test/CodeGen/X86/cldemote-builtins.c`
Purpose: verifies CLDEMOTE builtin exposure through both spellings.  
Key symbols/config: `test_cldemote` calls `_cldemote` and `_mm_cldemote` in one function; `RUN:` covers i386/x86_64 with `+cldemote`.  
Dependencies/integration: `<immintrin.h>`; both names must lower to `llvm.x86.cldemote`.  
Risks/study notes: aliasing between legacy and `_mm_` spellings is the main concern.

## `sources/llvm-project/clang/test/CodeGen/X86/cmp-avx-builtins-error.c`
Purpose: Sema negative test for AVX comparison intrinsics requiring 5-bit immediate predicates.  
Key symbols/config: `_mm_cmp_{pd,sd,ps,ss}` calls with immediate `32`; `expected-error` checks range `[0, 31]`.  
Dependencies/integration: `<immintrin.h>`; run with `-fsyntax-only -verify`.  
Risks/study notes: catches compile-time immediate validation, not IR lowering.

## `sources/llvm-project/clang/test/CodeGen/X86/cmpccxadd-builtins-error-32.c`
Purpose: negative test showing `_cmpccxadd_epi32` is unavailable on i386.  
Key symbols/config: single call under `+cmpccxadd` expecting “undeclared function”.  
Dependencies/integration: `<immintrin.h>`; pure header/Sema availability check.  
Risks/study notes: documents that this feature is 64-bit-only at the frontend surface.

## `sources/llvm-project/clang/test/CodeGen/X86/cmpccxadd-builtins-error.c`
Purpose: negative tests for CMPCCXADD immediate range and pointer-type checking on x86_64.  
Key symbols/config: `_cmpccxadd_epi{32,64}` with invalid condition code `16`, plus `_cmpccxadd_epi64` given `int *`; `expected-error` lines pin diagnostics.  
Dependencies/integration: `<immintrin.h>`; `-verify` Sema test only.  
Risks/study notes: validates both intrinsic immediate constraints `[0,15]` and typed-memory operand signatures.

## `sources/llvm-project/clang/test/CodeGen/X86/cmpccxadd-builtins.c`
Purpose: exhaustive positive CodeGen test for all 16 CMPCCXADD condition-code enumerators.  
Key symbols/config: `test_*` wrappers map each `_CMPCCX_*` macro to `_cmpccxadd_epi32/64`; `CHECK` lines assert the final immediate value passed to `llvm.x86.cmpccxadd{32,64}`.  
Dependencies/integration: `<immintrin.h>` and `<stddef.h>`; primarily tests enum-to-immediate frontend lowering.  
Risks/study notes: the file is repetitive by design and serves as the truth table for condition-code macro numbering.

## `sources/llvm-project/clang/test/CodeGen/X86/codemodel.cpp`
Purpose: tests per-global `__attribute__((model("...")))` emission into LLVM IR code model metadata.  
Key symbols/config: static/global variables `v1`, `v2`, templated `v3<int>`, and function-pointer global `v4`; `CHECK` asserts `code_model "small"` or `"large"` on each.  
Dependencies/integration: no headers; pure frontend IR generation test.  
Risks/study notes: template instantiation is included deliberately, so this is not only about ordinary globals but also attribute preservation through C++ instantiation paths.
