## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512bw-builtins.c`
Purpose: broad CIR/LLVM codegen coverage for AVX512BW mask and shuffle intrinsics, especially `__mmask32/__mmask64` helpers, unpack/shuffle builtins, sign-bit mask extraction, narrowing converts, and byte-align operations.

Important symbols/configuration: `RUN` lines exercise C and C++, CIR emission, CIR-to-LLVM emission, and legacy Clang codegen (`OGCG`) under `+avx512bw`; `-ffreestanding`, `-flax-vector-conversions=none`, and `-Wsign-conversion` keep builtin lowering explicit and strict. Core patterns are `cir.cast bitcast`, `cir.vec.shuffle`, `cir.{and,or,xor,not}`, `cir.call_llvm_intrinsic`, and FileCheck labels per wrapper function.

Dependencies/integration role: depends only on `<immintrin.h>` and LLVM intrinsic names such as `llvm.x86.avx512.kadd.{d,q}` / `ktest{c,z}.{d,q}`. It acts as a conformance bridge between user intrinsics, CIR canonical vector ops, and the expected final LLVM IR.

Risks: heavily brittle to exact shuffle masks and vector lane counts; out-of-range shift tests intentionally distinguish CIR/LLVM temporary-store behavior from optimized legacy IR `ret 0`; comments explicitly rely on helper inlining for `kmov`, so future non-inlined wrappers could invalidate assumptions.

Study notes: this file shows the main lowering strategy for mask types as “scalar integer <-> `<N x i1>` bitcast”, with logical ops staying in vector mask form and result predicates often materialized via compare-to-zero/all-ones. It is also a good reference for how CIR models masked selects via `cir.vec.ternary` and how pack/unpack intrinsics become layered `shufflevector` sequences.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512dq-builtins.c`
Purpose: tests AVX512DQ-specific mask arithmetic/logic, `movm/movepi*_mask`, lane insert intrinsics, and `fpclass` mask builtins across CIR, LLVM IR, and legacy codegen.

Important symbols/configuration: `RUN` lines cover C and C++, with one C++ path using `-fno-signed-char`; target feature is `+avx512dq`. Key checked intrinsics include `llvm.x86.avx512.kadd.{b,w}`, `ktest{c,z}.{b,w}`, and `llvm.x86.avx512.fpclass.{pd,ps}.512`; lane insertions are verified as explicit shuffles.

Dependencies/integration role: `<immintrin.h>` provides the wrappers; CIR lowers most logic via bitcasts to `<N x i1>`, vector boolean ops, and direct intrinsic calls. The file validates that mask widths `8/16` map correctly to byte/word forms and that FP classification masks remain vector-mask values until final repacking.

Risks: exact intrinsic spelling and lane-mask widths are easy to regress; C++ signed-char mode can change frontend typing around vector element signedness, so those runs are guarding subtle AST/codegen differences; insert tests depend on immediate constants staying constant-folded into fixed shuffle masks.

Study notes: useful comparison point against `avx512bw` and `avx512f`: DQ covers narrower mask widths and floating-point classification, while preserving the same CIR mask model. The `movepi*_mask` tests clearly show “sign bit extraction == signed compare against zero + bitcast to mask scalar”.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512f-builtins.c`
Purpose: large AVX512F baseline suite covering undefined-value intrinsics, shuffles/inserts/extracts, gathers/scatters, mask boolean helpers, rotate-right via funnel shifts, pack/narrow conversions, and arithmetic builtins like `mul_epi32/mul_epu32`.

Important symbols/configuration: `RUN` lines span C/C++, CIR and LLVM emission, plus Apple Darwin and MSVC legacy codegen; `+avx512f` is the central feature. Common checked forms are `cir.vec.shuffle`, `cir.vec.masked_load/store`-adjacent intrinsics, `cir.call_llvm_intrinsic "fshr"`, `masked gather/scatter` intrinsic names, and explicit compare/bitcast mask materialization.

Dependencies/integration role: depends on `<immintrin.h>` and many LLVM intrinsics, especially `llvm.x86.avx512.mask.gather.*`, `llvm.x86.avx512.mask.scatter.*`, vector funnel shifts, and vector reductions/selects induced by frontend headers. This is effectively the “core AVX512 CIR lowering matrix” for full-width vectors and mask16/mask8 behavior.

Risks: several `CIR:` comments for gather intrinsics visibly omit a closing quote in the comment text, which is a maintenance hazard for FileCheck readability and possibly matching; gather/scatter tests only verify intrinsic presence, not full operand structure; many extract/mask tests depend on precise shuffles and explicit zero/poison conventions.

Study notes: strongest file for learning CIR idioms. Repeated patterns include “scalar mask -> `<N x i1>` -> select/and/or -> repack”, “rotate right == `llvm.fshr` with splat immediate”, and “masked extract/convert == shuffle/trunc + `cir.vec.ternary`”. The undefined intrinsics are treated as zero-initialized in these expectations, not poison.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512f16c-builtins.c`
Purpose: covers half-to-float conversion builtins in AVX512 FP16 contexts, especially masked and mask-zero forms of `vcvtph2ps` and the round-control `_mm512_cvt_roundph_ps` family.

Important symbols/configuration: target features are `+avx512fp16 +avx512f +avx512vl`; the filename says `f16c`, but the active feature set is FP16-era AVX512. Checks focus on `cir.cast floating` from `!cir.f16` vectors to float vectors, `cir.vec.ternary` for masking, and `llvm.x86.avx512.mask.vcvtph2ps.512` for round-control variants.

Dependencies/integration role: uses `<immintrin.h>` plus raw builtins such as `__builtin_ia32_vcvtph2ps*_mask`; local typedefs `__v8hi`/`__v16hi` expose the header builtin ABI explicitly. It validates that CIR handles both pure vector casts and the intrinsic form used when explicit rounding control is requested.

Risks: file naming vs feature naming is easy to misread; mask-zero tests rely on zero-valued source vectors from `_mm*_setzero_ps()` rather than a dedicated zeroing intrinsic in CIR; round-mode tests assume `_MM_FROUND_NO_EXC` lowers to immediate `8`.

Study notes: this file cleanly separates two lowering styles. Plain masked conversions become `fpext + select`, while explicit round-control conversions stay as target intrinsics with passthrough vector, mask scalar, and rounding immediate.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512fp16-builtins.c`
Purpose: tests AVX512FP16-specific undefined-half-vector intrinsics, half reductions (`add/mul/max/min`), and FP16 `fpclass` mask operations.

Important symbols/configuration: `RUN` lines use `+avx512fp16` for CIR/LLVM and both C/C++ legacy codegen. Key checked operations are `cir.call_llvm_intrinsic "vector.reduce.{fadd,fmul,fmax,fmin}"`, wrapper calls marked `{nobuiltin, nobuiltins = [...]}`, and `llvm.x86.avx512fp16.fpclass.ph.512`.

Dependencies/integration role: depends on `<immintrin.h>` and CIR support for native `!cir.f16`/half vectors. Integration-wise this is the dedicated testbed for CIR’s FP16 scalar/vector semantics, especially reduction intrinsics that are not just target-specific x86 calls.

Risks: reductions are verified mostly by intrinsic selection, not by flags/fast-math policy beyond what appears in OGCG; “undefined” intrinsics again expect zero-like behavior; wrapper-call checks make these tests sensitive to frontend inlining decisions.

Study notes: useful for seeing where CIR uses generic LLVM reduction intrinsics instead of x86 intrinsics. FP16 `fpclass` follows the same mask-pack pattern as FP32/FP64 files, just at `__mmask32` width.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vbmi2-builtins.c`
Purpose: exercises AVX512VBMI2 shift-double builtins (`shldi/shrdi/shldv/shrdv`) for 16/32/64-bit lanes, including masked and mask-zero forms.

Important symbols/configuration: target feature is `+avx512vbmi2`; runs cover CIR, LLVM IR, and legacy IR. The central lowering is funnel-shift intrinsics `fshl`/`fshr`, with immediate shifts represented as splats and masked variants implemented with `cir.vec.ternary`.

Dependencies/integration role: depends on `<immintrin.h>` and LLVM generic funnel-shift intrinsics rather than x86-named intrinsics. CIR often bitcasts between `<8 x i64>` storage-shaped vectors and lane-accurate `<16 x i32>` / `<32 x i16>` views, showing how the frontend header ABI and operation width are reconciled.

Risks: many checks validate only presence of `fshl/fshr` and select, so operand-order regressions could slip through if FileCheck is too loose; variable-shift forms depend on helper wrapper calls like `_mm512_shldv_epi16`, making tests sensitive to whether those helpers remain explicit calls in CIR.

Study notes: this file is a compact reference for immediate-vs-variable rotate/shift-double lowering. Immediate forms go directly to `fshl/fshr` with splat constants; variable forms call helper wrappers or directly lower to vector funnel shifts, then apply mask selects.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vl-builtins.c`
Purpose: tests AVX512VL behavior on 128/256-bit gather intrinsics, rotates, lane inserts/shuffles, masked expand/load operations, and compress-store builtins.

Important symbols/configuration: target features are `+avx512f +avx512vl`; checks span CIR, LLVM, and OGCG. Notable constructs are `cir.call_llvm_intrinsic "x86.avx512.mask.gather3*"` variants, `cir.vec.masked_load` with explicit alignment, `masked.compressstore`, and `fshr`-based rotates for XMM/YMM widths.

Dependencies/integration role: depends on `<immintrin.h>` and LLVM masked memory intrinsics. This file is the VL-sized counterpart to `avx512f-builtins.c`, proving that the same conceptual operations lower correctly for reduced vector widths and adjusted mask slicing.

Risks: memory tests are alignment-sensitive and mostly check intrinsic selection rather than full pointer typing; several functions only verify prefix intrinsic names, so operand semantics are less covered than in the shuffle/mask tests; gather intrinsic mnemonics are cryptic and easy to mis-edit.

Study notes: best file for CIR’s explicit masked-load representation: `cir.vec.masked_load align(N)` mirrors LLVM `@llvm.masked.load.*` closely. It also shows how small-width masks are shuffled or truncated to match the actual lane count before use.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlbf16-builtins.c`
Purpose: verifies AVX512BF16 narrowing conversions from float to bf16 for VL-sized forms, including merge-masked and zero-masked variants.

Important symbols/configuration: target features are `+avx512f +avx512vl +avx512bf16`; all checks focus on calls to wrapper functions and the backend intrinsics `llvm.x86.avx512bf16.cvtneps2bf16.{512,256}` and `llvm.x86.avx512bf16.mask.cvtneps2bf16.128`.

Dependencies/integration role: depends on `<immintrin.h>` and native `bfloat` vector types in LLVM IR. Integration role is narrow but important: it verifies ABI/type plumbing for bf16 vector results and that mask width changes across 128/256/512-bit forms are preserved.

Risks: CIR checks are high-level wrapper-call checks, so they provide less structural coverage than files that inspect arithmetic/select internals; 128-bit forms use different intrinsic names (`mask.cvtneps2bf16.128`) than 256/512 forms, which is easy to regress.

Study notes: this file shows three lowering styles by width: direct 512/256 conversion intrinsics and a special masked 128-bit intrinsic that consumes `<4 x float>` plus passthrough bf16 vector and mask lanes.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vlbw-builtins.c`
Purpose: covers VL+BW mask-to-vector moves and sign-mask extraction for 8-bit and 16-bit lanes under 128/256/512-bit widths.

Important symbols/configuration: tests run under both `+avx512bw +avx512vl` and `+avx10.1-512 +avx512vl`; OGCG additionally covers Darwin with both AVX512BW and AVX10.1-512 combinations. Core patterns are mask scalar bitcast to `<N x i1>`, sign-extension to integer lanes for `movm`, and signed-less-than-zero compares for `movepi*_mask`.

Dependencies/integration role: depends on `<immintrin.h>` only. It extends the common mask-lowering scheme to narrower element sizes and confirms that AVX10.1-512 does not alter expected CIR/LLVM behavior for these builtins.

Risks: dual-feature coverage means target gating changes could alter which header implementation is selected; tests are exact about lane counts and sign-extension width, so any ABI reshaping in headers will ripple through.

Study notes: this is the small-lane analogue of the DQ/VLDQ movm/movepi-mask files. Comparing them is useful for seeing that the frontend consistently models “mask to vector integer” as sign-extension from `<N x i1>` regardless of destination lane width.

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/X86/avx512vldq-builtins.c`
Purpose: tests AVX512VL+DQ mask/vector conversions for 32-bit and 64-bit lanes, plus VL-sized `fpclass` mask operations and a few insert helpers.

Important symbols/configuration: target features are `+avx512dq +avx512vl`; OGCG runs on Darwin. Important symbols are `_mm{,256,512}_movm_epi{32,64}`, `_mm{,256}_movepi{32,64}_mask`, insert shuffles, and `llvm.x86.avx512.fpclass.{pd,ps}.{128,256}`.

Dependencies/integration role: depends on `<immintrin.h>` and CIR vector shuffles to adapt small scalar masks to 2-/4-lane vectors or to repack 2-/4-lane predicate results back into `__mmask8`. It fills the width gap between full-width `avx512dq` and BW/VL mask coverage.

Risks: some fpclass tests require two-step repacking through zero-extended shuffled `<8 x i1>` masks, which is subtle and brittle; these are especially sensitive to frontend choices about how `__mmask8` is represented for 2- and 4-lane predicates.

Study notes: this file makes the mask ABI mismatch explicit: 128/256-bit `pd/ps` predicates naturally produce 2 or 4 lanes, but the user-visible type is still `__mmask8`, so CIR must shuffle predicate bits into an 8-bit container before the final bitcast.
