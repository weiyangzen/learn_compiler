## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef.c`
Purpose: codegen test for scalar SVE `svundef_*` ACLE builtins across signed/unsigned integer, FP, `mfloat8`, and `bfloat16` vector types. It checks that each wrapper returns raw LLVM `undef` of the expected scalable vector type in both C and C++, and also compiles under `+sve` and `+sme`.
Important symbols/config: `MODE_ATTR` conditionally adds `__arm_streaming` under SME; each `test_svundef_*` is a one-line wrapper around `<arm_sve.h>` builtins. Integration role is to pin Clang header/builtin lowering and ABI surface for “undefined vector value” constructors. Main risk is semantic fragility around LLVM `undef`/poison evolution: these tests intentionally assert exact IR spelling.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef2.c`
Purpose: same pattern as `acle_sve_undef.c`, but for tuple-returning `svundef2_*` builtins returning `x2` SVE aggregates. Checks exact LLVM IR aggregate return types like `{ <vec>, <vec> } undef`, plus C/C++ mangling and `+sve`/`+sme` acceptance with `-fclang-abi-compat=latest`.
Important symbols/config: wrappers such as `test_svundef2_s8` through `test_svundef2_bf16`; `MODE_ATTR` again exercises streaming mode compatibility. Integration role is ABI-sensitive coverage for tuple ACLE constructors. Risk: aggregate return layout is ABI-coupled, so these tests are brittle by design if tuple representation changes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef3.c`
Purpose: validates `svundef3_*` lowering for `x3` SVE tuple types. The FileCheck expectations require a direct `ret { <vec>, <vec>, <vec> } undef` for each supported element kind.
Important symbols/config: `MODE_ATTR`, `<arm_sve.h>`, and wrappers over `svundef3_*`; both C and C++ names are checked, plus `+sve`/`+sme` compile-only runs with latest ABI mode. Integration role is tuple-width expansion coverage beyond `x2`. Risk/study note: this file is structurally repetitive; if one tuple-family builtin mapping changes, the whole family likely needs synchronized updates.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_undef4.c`
Purpose: extends undef coverage to `svundef4_*` ACLE builtins returning `x4` tuples. It asserts exact scalable aggregate return types for integer, FP, `mfloat8`, and `bfloat16`.
Important symbols/config: same `MODE_ATTR` pattern; wrappers like `test_svundef4_f64` and `test_svundef4_bf16`; latest ABI compile checks include SME streaming compatibility. Integration role is maximal tuple-size coverage in this undef family. Risk: exact aggregate IR and ABI spelling are intentionally locked, so backend/frontend representation refactors will break this test.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_unpkhi.c`
Purpose: tests `svunpkhi` ACLE builtins, which widen the high half of a vector or predicate. It verifies signed (`sunpkhi`), unsigned (`uunpkhi`), and predicate (`punpkhi`) lowering, including overloaded and non-overloaded ACLE spellings.
Important symbols/config: `SVE_ACLE_FUNC` switches between overloaded and suffixed names; wrappers cover `s16/s32/s64`, `u16/u32/u64`, and `svbool_t`. Integration role is frontend name resolution plus mapping to exact LLVM intrinsics such as `llvm.aarch64.sve.sunpkhi.*` and predicate conversions back to `svbool_t`. Risk: predicate tests depend on the current “narrow intrinsic then convert to `svbool`” lowering sequence, not just semantic equivalence.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_unpklo.c`
Purpose: mirrors `unpkhi` for low-half unpack/widen operations via `svunpklo`. It checks lowering to `sunpklo`, `uunpklo`, and `punpklo` LLVM intrinsics, under plain and overloaded ACLE forms and under SVE/SME compile modes.
Important symbols/config: `MODE_ATTR` is present here, unlike `unpkhi`; `SVE_ACLE_FUNC` handles the overload switch. Integration role is coverage of the sibling low-half path and its predicate conversion helpers. Risk/study note: because high/low files are near-identical, they are easy to drift out of sync when new types or mode attributes are added.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_usdot.c`
Purpose: codegen test for unsigned-by-signed dot-product accumulation builtins `svusdot*`, gated by `+i8mm`. It covers vector-vector, vector-scalar (`_n_`), and lane-indexed forms, checking exact intrinsic selection and scalar splat lowering.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and target features `+sve +i8mm`; lane wrappers hardcode indices 0..3 and expect `llvm.aarch64.sve.usdot.lane.*`. Integration role is important because these builtins are feature-gated and ABI-sensitive. Risks: scalar form depends on current explicit `insertelement`/`shufflevector` splat lowering, and lane tests are brittle if constant handling changes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp1-fp64.c`
Purpose: validates q-suffixed `svuzp1q` ACLE builtins under `+f64mm`, including integer, FP, and `bfloat16` forms. It checks lowering to `llvm.aarch64.sve.uzp1q.*` intrinsics for both overloaded and non-overloaded spellings.
Important symbols/config: `SVE_ACLE_FUNC`, `-fclang-abi-compat=latest`, and `+f64mm +sve`; there is no `MODE_ATTR`/SME coverage in this file. Integration role is a feature-specific variant of unzip-half codegen. Risk/study note: this file is not testing semantics of element rearrangement, only that the correct q-form builtin reaches the right LLVM intrinsic.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp1.c`
Purpose: general SVE `svuzp1` codegen coverage, including integers, FP, `bfloat16`, and predicate-width-specific boolean forms `b8/b16/b32/b64`. It verifies plain `uzp1` lowering, overloaded naming, C/C++ mangling, and SME streaming compatibility.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and direct calls to specialized boolean entry points like `svuzp1_b16`. Integration role is broader than the `-fp64` variant because it also exercises predicate overload surface and type-specific LLVM intrinsic names (`uzp1.b16`, etc.). Risk: boolean forms use distinct intrinsic spellings from data-vector forms, so they are a likely regression point in builtin dispatch.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp2-fp64.c`
Purpose: companion to `uzp1-fp64`, but for q-suffixed second-half unzip operations `svuzp2q`. It checks exact lowering to `llvm.aarch64.sve.uzp2q.*` under `+f64mm`.
Important symbols/config: only `SVE_ACLE_FUNC`, overloaded-form coverage, and `-fclang-abi-compat=latest` are relevant here. Integration role is to ensure both members of the q-suffixed unzip family stay wired correctly. Risk: purely structural/autogenerated coverage; it will not catch semantic miscompiles that still preserve intrinsic spelling.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_uzp2.c`
Purpose: general SVE `svuzp2` lowering tests across integer, FP, `bfloat16`, and predicate `b8/b16/b32/b64` forms. It mirrors `uzp1.c` but expects `llvm.aarch64.sve.uzp2*` intrinsics.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, overloaded/non-overloaded ACLE paths, and direct bool helper calls like `svuzp2_b64`. Integration role is family-completeness for unzip codegen and ACLE name resolution. Risk/study note: the close parallel with `uzp1.c` means maintenance errors are likely to be copy/paste related.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_whilele.c`
Purpose: tests `svwhilele_*` predicate-generation builtins for signed/unsigned 32-bit and 64-bit scalar bounds, and for all predicate granularities `b8/b16/b32/b64`. It verifies both direct-width predicates and conversions back to full `svbool_t`.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and the fact that unsigned variants lower to `whilels` intrinsics while signed variants use `whilele`. Integration role is critical for frontend selection of signed vs unsigned intrinsic families and for predicate-width conversion helpers. Risk: exact conversion sequences (`convert.to.svbool`) are asserted, so legalization changes may require broad updates.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_whilelt.c`
Purpose: companion test for strict-less-than predicate generation via `svwhilelt_*`. It covers the same signed/unsigned and `b8/b16/b32/b64` matrix as `whilele.c`.
Important symbols/config: unsigned calls map to `whilelo`, signed calls to `whilelt`; `MODE_ATTR` and `SVE_ACLE_FUNC` drive mode and name resolution. Integration role is to pin the compare-flavor split and predicate-width normalization to `svbool_t`. Risk/study note: these while-tests are sensitive to both intrinsic name selection and predicate vector width in IR, so they catch frontend dispatch bugs more than optimizer issues.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_wrffr.c`
Purpose: minimal test for `svwrffr`, checking that the ACLE wrapper lowers to a single `llvm.aarch64.sve.wrffr` call. It also checks C++ mangling and plain `+sve` compile success.
Important symbols/config: only `<arm_sve.h>` and a single `svbool_t` parameter are involved; no overloaded-name or SME-path machinery. Integration role is smoke coverage for the FFR write builtin. Risk is low, but the test is intentionally narrow and would miss calling-convention regressions beyond intrinsic emission.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip1-fp64.c`
Purpose: validates q-suffixed `svzip1q` builtins under `+f64mm` for integer, FP, and `bfloat16` vectors. It checks mapping to `llvm.aarch64.sve.zip1q.*` intrinsics under both overloaded and explicit ACLE APIs.
Important symbols/config: `SVE_ACLE_FUNC`, `-fclang-abi-compat=latest`, and `+f64mm +sve`. Integration role is feature-specific zip interleave coverage. Risk: like the unzip q-tests, it locks spelling and overload resolution, not runtime behavior.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip1.c`
Purpose: general `svzip1` lowering coverage across integer, FP, `bfloat16`, and predicate `b8/b16/b32/b64` forms, with overloaded-name and SME streaming checks. It expects `llvm.aarch64.sve.zip1.*` or boolean-specific variants like `zip1.b32`.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and direct boolean builtin calls for predicate forms. Integration role is to verify the non-q zip frontend surface and predicate-specialized lowering. Risk: boolean and non-boolean zip paths use different intrinsic namespaces, so dispatch bugs could be type-specific.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip2-fp64.c`
Purpose: companion q-form coverage for `svzip2q` under `+f64mm`. It verifies exact lowering for integer, FP, and `bfloat16` types to `llvm.aarch64.sve.zip2q.*`.
Important symbols/config: `SVE_ACLE_FUNC`, overloaded-form switch, latest-ABI mode, and feature gating with `+f64mm`. Integration role is family completeness for q-form zip operations. Risk/study note: this is another autogenerated mapping test; changes in intrinsic naming or header aliases will be caught immediately.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_zip2.c`
Purpose: general SVE `svzip2` codegen test, covering integer, FP, `bfloat16`, and predicate-width variants plus overloaded forms and SME streaming mode. It checks lowering to `llvm.aarch64.sve.zip2.*` or boolean-specific `zip2.b*`.
Important symbols/config: `MODE_ATTR`, `SVE_ACLE_FUNC`, and dedicated bool helper entry points. Integration role is the second-half sibling of `zip1.c`, keeping the interleave family fully covered. Risk: repetitive matrix-style coverage makes omissions easy if new element types are introduced elsewhere.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vector-arith-ops.c`
Purpose: broad language-level operator test for SVE vector types, not ACLE builtins: arithmetic operators, compound assignments, scalar broadcasting, literal folding, unary plus/minus, and integer remainder. It checks that Clang lowers C operators on `sv*` types directly to LLVM scalable-vector ops (`add`, `fadd`, `sdiv`, `urem`, etc.).
Important symbols/config: plain `<arm_sve.h>` typedefs; RUN pipeline uses `opt -passes=sroa`; scalar mixed forms are expected to lower via `insertelement` + `shufflevector` splats. Integration role is important because it validates front-end language support for SVE types as first-class arithmetic vectors. Risks: exact splat IR is brittle, and there is no behavioral guard around UB cases like divide/remainder by zero.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vector-bits-codegen.c`
Purpose: assembly-level test for loop vectorization with fixed `vscale` settings, counting emitted `str` instructions in the generated SVE loop. It uses a simple `a[i] += b[i]` loop plus `#pragma clang loop vectorize(enable)`.
Important symbols/config: compile runs vary `-mvscale-min/-mvscale-max` across 2/4/8/16 and check different store counts under `CHECK256/512/1024/2048`; `-tail-folding-policy=dont-fold-tail` stabilizes codegen. Integration role is backend/codegen validation that scalable-vector width materially changes emitted instruction count. Risk: very backend-scheduling-sensitive and assembly-structure-sensitive; minor codegen improvements can invalidate counts without a functional regression.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vector-bitwise-ops.c`
Purpose: language-level operator coverage for bitwise operations on SVE vector types and predicates: `&`, `|`, `^`, and `~`. It checks that boolean vectors stay in predicate form while integer vectors lower to scalable-vector bitwise LLVM ops, with complement expressed as xor against all-ones.
Important symbols/config: simple wrappers over `<arm_sve.h>` types; RUN uses LLVM IR plus `sroa`; predicate complement expects `splat (i1 true)`. Integration role is to validate that Clang treats SVE vector typedefs like vector operands in normal C expressions. Risk/study note: there is no FP coverage here because bitwise ops are only exercised on predicate/integer SVE types.

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-vector-compare-ops.c`
Purpose: language-level comparison operator coverage for SVE vectors and predicates: equality/inequality and ordered relational comparisons across integer, unsigned, floating-point, and bool types. It verifies that result masks are returned either as `svbool_t` or sign-extended integer vectors, depending on the function’s declared return type.
Important symbols/config: comparisons lower to `icmp`/`fcmp` on scalable vectors, then `sext` from `<... x i1>` to integer element vectors for non-bool returns; floating-point uses ordered predicates like `oeq`, `olt`, `oge`. Integration role is to pin Clang’s type system and result-conversion rules for vector comparisons on SVE typedefs. Risks: these tests depend on current choice of `sext` mask materialization and on ordered FP compare semantics, so any frontend semantic change will cascade widely.
