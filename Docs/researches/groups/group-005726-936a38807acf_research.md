## `sources/llvm-project/clang/test/CodeGen/X86/avx512cd-builtins.c`
- Purpose: CodeGen regression test for AVX-512CD intrinsics, checking both emitted LLVM IR and `constexpr` evaluation paths in C/C++ and under the experimental constant interpreter.
- Configuration: `RUN:` lines cover `x86_64` and `i386`, C and C++, `-ffreestanding`, `-flax-vector-conversions=none`, `-Wall -Werror`, and `+avx512cd`. `UNSUPPORTED: target=arm{{.*}}` documents an arm-side crash, with a linked LLVM issue.
- Important symbols: wrappers for `_mm512_conflict_epi64/epi32`, masked and maskz variants, `_mm512_lzcnt_epi32/epi64`, `_mm512_broadcastmb_epi64`, and `_mm512_broadcastmw_epi32`. `TEST_CONSTEXPR(...)` plus `match_v8di` / `match_v16si` validate functional semantics at compile time.
- Dependencies: `<immintrin.h>` supplies the intrinsic interfaces; `"builtin_test_helpers.h"` supplies the constexpr/assertion helpers used throughout.
- Integration role: verifies Clang lowers conflict-detection builtins to `@llvm.x86.avx512.conflict.{q,d}.512`, lowers lzcnt via generic `llvm.ctlz` plus explicit zero-handling selects, and expands broadcast-from-mask intrinsics into scalar mask extension plus vector assembly operations.
- Risks: FileCheck patterns are intentionally structural and can break on harmless IR reshaping; the lzcnt checks are sensitive to zero-input semantics; constexpr coverage makes this file guard both frontend constant folding and backend lowering, so failures can come from either layer.
- Study notes: the most instructive parts are the contrast between direct intrinsics vs masked/maskz forms, and the explicit `ctlz(..., true)` plus zero-fixup sequence, which shows Clang preserving architectural lzcnt behavior rather than relying on raw LLVM undefined-zero semantics.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512copy-builtins.c`
- Purpose: narrow CodeGen test for AVX10.2 “copy/move” style vector intrinsics.
- Configuration: single `RUN:` uses `+avx10.2`, `x86_64-unknown-unknown`, pedantic warnings, and disables the GNU statement-expression warning.
- Important symbols: `test_mm_move_epi32` and `test_mm_move_epi16`, exercising `_mm_move_epi32` and `_mm_move_epi16`.
- Dependencies: `<immintrin.h>` and `<stddef.h>`; no helper header or constexpr checks here.
- Integration role: confirms these intrinsics lower to pure `shufflevector` IR with the expected lane-selection masks, rather than custom target intrinsics.
- Risks: very small surface area, but highly sensitive to lane order conventions; any header-side semantic change would immediately change the shuffle masks.
- Study notes: this file is useful as a “header builtin expansion” example rather than a target-intrinsic example; the checks show exactly which lanes are kept and which become copied-from-upper/poison positions.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512dq-builtins-constrained.c`
- Purpose: verifies AVX-512DQ integer-to-float conversion intrinsics choose constrained FP IR under strict exception behavior and ordinary `sitofp`/`uitofp` otherwise.
- Configuration: `REQUIRES: x86-registered-target`; dual `RUN:` modes for unconstrained vs `-ffp-exception-behavior=maytrap -DSTRICT=1`; both IR and assembly checked. `#pragma float_control(except, on)` is enabled only in `STRICT` mode to force AST-level strict FP metadata.
- Important symbols: conversion families for signed/unsigned 64-bit integers to `pd`/`ps`, plus masked, maskz, and explicit-rounding variants such as `_mm512_cvtepi64_pd`, `_mm512_cvt_roundepu64_ps`, etc.
- Dependencies: `<immintrin.h>` only. Check prefixes distinguish `UNCONSTRAINED`, `CONSTRAINED`, `COMMON`, `COMMONIR`, and `CHECK-ASM`.
- Integration role: tests Clang’s strict-FP lowering contract: plain conversions become `llvm.experimental.constrained.{sitofp,uitofp}.*` with `round.tonearest` and `fpexcept.strict`, while explicit-rounding intrinsics still route through AVX-512 target intrinsics like `@llvm.x86.avx512.sitofp.round...` / `uitofp.round...`.
- Risks: the test is explicitly guarding against accidental propagation of `fpexcept.maytrap`; it would catch subtle AST-vs-command-line metadata bugs rather than just backend instruction selection bugs.
- Study notes: the key distinction is “semantic FP strictness” vs “instruction-specific rounding control.” Masked variants always add `select`-based merge/zero behavior on top of whichever conversion form is chosen.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512dq-builtins.c`
- Purpose: broad AVX-512DQ builtin coverage test spanning mask logic, mask tests, arithmetic/bitwise operations, conversion families, range/reduce/fpclass intrinsics, and lane extract/insert/broadcast helpers, with heavy constexpr validation.
- Configuration: `RUN:` matrix covers C/C++, `x86_64` and `i386`, and repeats under `-fexperimental-new-constant-interpreter`. Uses `-ffreestanding`, `-flax-vector-conversions=none`, `-Wall -Werror`.
- Important symbols: several clusters:
  - Mask operations: `_knot_mask8`, `_kand*`, `_kor*`, `_kxor*`, `_kxnor*`, `_kortest*`, `_ktest*`, `_kadd*`, shifts, load/store, mask conversion helpers.
  - Vector ops: `_mm512_mullo_epi64`, bitwise `xor/or/and/andnot` on `ps/pd`.
  - Conversion ops: many `cvt*` / `cvtt*` signed and unsigned 64-bit conversions to/from `ps/pd`.
  - Miscellaneous AVX-512DQ features: `range*`, `reduce*`, `fpclass*`, mov-mask/movm, broadcast/extract/insert families.
- Dependencies: `<immintrin.h>` and `"builtin_test_helpers.h"`. The helper header is used extensively via `TEST_CONSTEXPR` and vector matcher macros.
- Integration role: this is a major header-to-IR conformance file. It checks whether Clang emits generic IR (`and`, `or`, `xor`, `mul`, `shufflevector`, `select`) where appropriate, and target intrinsics (`@llvm.x86.avx512.*`) where AVX-512-specific semantics are required.
- Risks: very broad scope means failures are not localized by feature family; many checks depend on exact shuffle masks and bitcast-to-`<N x i1>` representations of `__mmask*`, so small IR canonicalization changes can cause churn. The constexpr coverage also makes header implementation details observable.
- Study notes: the file is especially useful for understanding which AVX-512 intrinsics are “real” LLVM target intrinsics versus simple header expansions into generic IR. The mask sections also document Clang’s internal model of `__mmask8/__mmask16` as scalar integers bitcast to predicate vectors.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins-constrained-cmp.c`
- Purpose: exhaustive mapping test for AVX-512F compare-mask intrinsics under strict FP mode, focusing on compare predicate immediates and rounding/SAE flags.
- Configuration: single `RUN:` with `-ffp-exception-behavior=strict`, `+avx512f`, emitted LLVM IR checked by `FileCheck`.
- Important symbols: `_mm512_cmp_round_ps_mask`, `_mm512_mask_cmp_round_ps_mask`, `_mm512_cmp_ps_mask`, `_mm512_mask_cmp_ps_mask`, and the full parallel `pd` family. Every `_CMP_*` predicate from 0 through 31 is exercised explicitly.
- Dependencies: `<immintrin.h>` only.
- Integration role: confirms Clang encodes compare predicates as the correct immediate operand to `@llvm.x86.avx512.mask.cmp.{ps,pd}.512`, and that round/no-exception variants pass the expected final immediate (`i32 8` here for `_MM_FROUND_NO_EXC`) instead of changing to constrained generic FP compares.
- Risks: repetitive but valuable for preventing off-by-one predicate bugs in headers or builtin lowering. Because it only checks one lowering form, backend instruction selection errors beyond intrinsic selection are outside scope.
- Study notes: this file shows that AVX-512 compare intrinsics stay target-specific even in strict FP mode; unlike sqrt/conversion tests, the strictness here is represented by the instruction’s control immediate, not by `llvm.experimental.constrained.*` intrinsics.

## `sources/llvm-project/clang/test/CodeGen/X86/avx512f-builtins-constrained.c`
- Purpose: strict-FP CodeGen test for AVX-512F builtins involving sqrt and half/float conversion paths, plus scalar masked sqrt forms.
- Configuration: `REQUIRES: x86-registered-target`; IR tested for Linux and MS-style modes, constrained and unconstrained FP modes, plus assembly checks. `STRICT` enables `#pragma float_control(except, on)` to ensure AST-derived strictness.
- Important symbols: `_mm512_sqrt_{pd,ps}` and masked/maskz variants; `_mm_mask{,z}_sqrt_{sd,ss}` scalar-lane forms; `_mm512_cvt_roundps_ph`, `_mm512_cvt_roundph_ps`, and `_mm512_cvtph_ps` families.
- Dependencies: `<immintrin.h>` only. Check prefixes separate generic IR expectations from constrained/unconstrained behavior.
- Integration role: verifies three lowering styles:
  - vector sqrt lowers to generic `llvm.sqrt.*` or constrained `llvm.experimental.constrained.sqrt.*`;
  - masked vector forms combine the computed result with original/zero lanes via predicate `select`;
  - half/float conversion intrinsics use AVX-512 target intrinsics for explicit-rounding forms, but generic `fpext` or constrained `fpext` for `_mm512_cvtph_ps`.
- Risks: the scalar masked sqrt checks are order-sensitive because they inspect element extraction, scalar operation, mask-bit extraction, select, and reinsertion. The file also guards cross-target frontend behavior by including Windows/MS compatibility runs.
- Study notes: the most revealing contrast is between `_mm512_cvtph_ps` and the explicit-rounding conversion intrinsics: one is modeled as generic half-to-float extension with optional constrained FP semantics, while the rounding-controlled ones map directly to AVX-512 conversion intrinsics.
