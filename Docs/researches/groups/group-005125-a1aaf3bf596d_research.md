## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpge.c`
- Purpose: CodeGen regression test for SVE ACLE `svcmpge*` families, checking that Clang lowers greater-than-or-equal comparisons to the expected AArch64 SVE LLVM intrinsics across integer, floating-point, scalar-splat (`_n_`), and wide forms.
- Important symbols/configuration: `MODE_ATTR` adds `__arm_streaming` under `__ARM_FEATURE_SME`; `SVE_ACLE_FUNC` switches between full-name and overloaded ACLE spellings; `RUN:` lines exercise C and C++, with and without `SVE_OVERLOADED_FORMS`, under `+sve`, plus syntax-only assembly generation under `+sve` and `+sme`.
- Dependencies: `<arm_sve.h>` supplies the ACLE vector/predicate types and builtin declarations; expected IR relies on AArch64 SVE intrinsics such as `llvm.aarch64.sve.cmpge*`, `cmphs*` for unsigned `>=`, `fcmpge*`, and `convert.{from,to}.svbool` for narrower lane widths.
- Integration role: This file validates frontend builtin selection, predicate-width handling, scalar splat lowering via `insertelement`/`shufflevector`, and `wide` lowering (`cmpge.wide` / `cmphs.wide`) where narrow vectors compare against 64-bit lanes.
- Risks and study notes: Unsigned `>=` is not lowered to `cmpge` but to `cmphs`, so signedness bugs would show up here; 8-bit predicates skip `svbool` conversion while 16/32/64-bit lanes require it; scalar and floating variants are especially useful for understanding how ACLE surface APIs map onto a small set of backend intrinsics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpgt.c`
- Purpose: Verifies lowering of SVE ACLE `svcmpgt*` greater-than operations for signed, unsigned, floating, scalar-splat, and wide comparison forms.
- Important symbols/configuration: The same `MODE_ATTR` and `SVE_ACLE_FUNC` macros let one source cover streaming-mode declarations plus overloaded/non-overloaded ACLE names; `RUN:` coverage again spans C, C++, `SVE_OVERLOADED_FORMS`, and both `+sve` and `+sme`.
- Dependencies: Uses `<arm_sve.h>` types and expects `llvm.aarch64.sve.cmpgt*` for signed integer comparisons, `cmphi*` for unsigned strict-greater-than, `fcmpgt*` for FP, plus `convert.from/to.svbool` on sub-byte predicate widths and `*.wide` intrinsics for mixed-width comparisons.
- Integration role: This is a direct frontend-to-IR mapping test for strict comparisons, ensuring the builtin resolver chooses the correct signed/unsigned backend opcodes and that scalar `_n_` arguments are expanded into vector splats before comparison.
- Risks and study notes: The main semantic trap is unsigned lowering through `cmphi` rather than `cmpgt`; wide variants confirm a separate intrinsic family exists instead of composing casts plus normal compare; the repeated C++ mangling checks ensure these ACLE builtins remain stable in both language modes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmple.c`
- Purpose: Tests `svcmple*` less-than-or-equal lowering, with emphasis on the fact that many non-wide forms are implemented by operand reversal onto existing `>=` intrinsics rather than distinct backend opcodes.
- Important symbols/configuration: Same test harness macros and `RUN:` matrix as the other files; the checked IR makes operand order part of the contract, since `svcmple(op1, op2)` is expected to lower as compare-`op2 >= op1`.
- Dependencies: Relies on `<arm_sve.h>` plus LLVM intrinsics `cmpge*`, `cmphs*`, and `fcmpge*` for ordinary and scalar forms, while wide forms use dedicated `cmple.wide` / `cmpls.wide` intrinsics; narrower element sizes again require `svbool` conversion shims.
- Integration role: This file guards a frontend canonicalization path: Clang can satisfy `<=` by swapping operands into an existing `>=` builtin family, except for wide operations where dedicated backend intrinsics are selected.
- Risks and study notes: Operand-swapping is the core risk here, especially for `_n_` scalar forms where the splat must appear on the left side of the compare in IR; unsigned wide uses `cmpls.wide`, which is easy to confuse with `cmphs` used by the non-wide unsigned paths.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmplt.c`
- Purpose: CodeGen coverage for `svcmplt*` less-than operations, checking that Clang either reverses operands into strict-greater-than intrinsics or selects dedicated wide less-than intrinsics.
- Important symbols/configuration: The file reuses the shared harness (`MODE_ATTR`, `SVE_ACLE_FUNC`, C/C++ and overloaded-form `RUN:` lines), but the interesting checked detail is that non-wide IR expects `op2 > op1` rather than a distinct generic `cmplt` opcode.
- Dependencies: Depends on `<arm_sve.h>` and the LLVM intrinsic families `cmpgt*`, `cmphi*`, and `fcmpgt*` for standard/scalar cases, plus `cmplt.wide` and `cmplo.wide` for signed and unsigned wide comparisons; `convert.from/to.svbool` appears for 16/32/64-bit lane predicates.
- Integration role: This file documents Clang’s lowering strategy for strict-less-than ACLE builtins and ensures wide operations do not accidentally reuse the operand-reversal scheme when a dedicated backend intrinsic exists.
- Risks and study notes: Unsigned ordinary/scalar paths use reversed `cmphi`, while unsigned wide paths use `cmplo.wide`; that split is easy to mis-implement. This file is a good reference for which comparison families are aliases in the frontend and which have first-class backend support.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_cmpne.c`
- Purpose: Verifies lowering of SVE ACLE `svcmpne*` not-equal operations for integer and floating vectors, scalar-splat forms, and signed wide forms visible in this file.
- Important symbols/configuration: Same shared harness macros and `RUN:` coverage; unlike ordered comparisons, the checked IR largely uses one direct intrinsic family (`cmpne` / `fcmpne`) instead of signedness-specific opcode variants.
- Dependencies: Uses `<arm_sve.h>` and expects `llvm.aarch64.sve.cmpne*`, `fcmpne*`, `cmpne.wide*`, plus `convert.from/to.svbool` for narrower predicates and `insertelement`/`shufflevector` splats for `_n_` scalar arguments.
- Integration role: This test confirms that equality-style comparisons bypass the signed/unsigned opcode split seen in `cmpge/cmpgt/cmple/cmplt`, making it a useful control case for the ACLE builtin lowering pipeline.
- Risks and study notes: Because signed and unsigned ordinary forms share the same IR opcode, a frontend bug here is more likely to involve lane-width/predicate handling than intrinsic selection. In the visible excerpt, wide coverage is only present for signed forms, so this file is narrower than the ordered-comparison tests.
