## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcaddq.c`
Purpose: exhaustive CodeGen coverage for MVE complex add intrinsics `vcaddq*`, including rotation forms `rot90` and `rot270`, across integer and floating vector widths, plus masked `_m` and “don’t care inactive lanes” `_x` variants.

Important symbols/configuration: `RUN` lines require `thumbv8.1m.main`, `+mve.fp`, hard float ABI, and test both direct typed intrinsics and generic overloads via `-DPOLYMORPHIC`. `CHECK` patterns verify lowering to `@llvm.arm.mve.vcaddq.*` and `@llvm.arm.mve.vcaddq.predicated.*`; rotation is encoded as immediate `i32 0/1` in the second intrinsic argument, while the first immediate stays `i32 1` in all visible cases. `_m` variants feed an explicit `inactive` vector, `_x` variants pass `undef`.

Dependencies: `arm_mve.h`; LLVM MVE intrinsics; predicate materialization helper `@llvm.arm.mve.pred.i2v.*`.

Integration role: confirms Clang’s MVE header overloads, typed entry points, predicate conversion, and rotation encoding agree with the LLVM IR ABI for complex-add instructions.

Risks: large repetitive matrix means maintenance errors can hide in copy-paste; the rotation/control immediates are easy to regress silently; `_m` vs `_x` semantics depend on preserving `inactive` vs `undef` exactly.

Study notes: use this file as the reference for MVE predication conventions in tests: `mve_pred16_t` is zero-extended to `i32`, converted to lane masks, then threaded into predicated intrinsics. Compare typed and polymorphic forms to understand header overload resolution.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vclz.c`
Purpose: tests count-leading-zeros (`vclzq*`) and count-leading-sign-bits (`vclsq*`) lowering for MVE vectors, including masked `_m` and `_x` forms.

Important symbols/configuration: `RUN` lines use `+mve` rather than `+mve.fp`, showing these are integer MVE operations. Plain `vclzq_*` lowers to generic LLVM `llvm.ctlz.*` with `is_zero_undef = false`; plain `vclsq_*` lowers to target-specific `@llvm.arm.mve.vcls.*`. Predicated forms lower to `@llvm.arm.mve.clz.predicated.*` and `@llvm.arm.mve.cls.predicated.*`. `POLYMORPHIC` checks overloaded `vclzq`, `vclsq`, `*_m`, `*_x`.

Dependencies: `arm_mve.h`; generic LLVM `ctlz`; MVE predicate conversion intrinsic.

Integration role: validates that Clang selects generic IR where legal (`ctlz`) and target-specific MVE intrinsics where required (`vcls`), while preserving masked lane semantics.

Risks: split lowering path means regressions can come from either generic IR combining or MVE intrinsic selection. `_x` forms again rely on `undef` inactive lanes, which is semantically distinct from merge forms.

Study notes: useful contrast file for understanding when Arm MVE intrinsics map to generic LLVM operations versus dedicated `llvm.arm.mve.*` intrinsics.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcmlaq.c`
Purpose: tests complex multiply-accumulate intrinsics `vcmlaq*` for `f16` and `f32`, including rotations `0/90/180/270` and masked `_m` forms.

Important symbols/configuration: requires `+mve.fp`. All unmasked forms lower to `@llvm.arm.mve.vcmlaq.v8f16` or `.v4f32` with rotation encoded as immediate `i32 0..3`. Masked forms lower to `@llvm.arm.mve.vcmlaq.predicated.*` after predicate conversion. `POLYMORPHIC` verifies overloaded names like `vcmlaq_rot180`.

Dependencies: `arm_mve.h`; MVE FP complex MAC intrinsics; predicate materialization helpers.

Integration role: exercises Clang’s encoding of complex-rotation immediates for three-operand accumulate instructions and confirms polymorphic wrappers match typed names.

Risks: immediate rotation mapping is the key ABI detail; a front-end/header bug could still type-check while emitting the wrong rotation code. Coverage is only for `_m`, not `_x`, in the visible file.

Study notes: compare with `vcmulq.c`; this file shows the accumulate form’s operand order and absence of inactive merge operand in the predicated intrinsic signature.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcmulq.c`
Purpose: tests complex multiply intrinsics `vcmulq*` for `f16`/`f32`, with all four rotations plus both merge-masked `_m` and undefined-inactive `_x` variants.

Important symbols/configuration: same `+mve.fp` setup as other complex FP tests. Unmasked forms lower to `@llvm.arm.mve.vcmulq.*` with rotation immediate `0..3`. `_m` lowers to `@llvm.arm.mve.vcmulq.predicated.*` with explicit `inactive` vector; `_x` uses the same predicated intrinsic but passes `undef`. Notably, the source uses `#ifdef polymorphic` (lowercase) for all `_m` functions, unlike uppercase `POLYMORPHIC` elsewhere.

Dependencies: `arm_mve.h`; LLVM MVE complex multiply intrinsics; predicate conversion intrinsic.

Integration role: validates typed and overloaded header forms for complex multiply and preserves the IR distinction between merge and non-merge masked APIs.

Risks: the lowercase `polymorphic` macro in `_m` tests means the `-DPOLYMORPHIC` run will not exercise the overloaded `_m` branches in this file. The typed branch is still checked, but polymorphic coverage is partially missing in the visible source.

Study notes: this file is a good example of a subtle test-harness defect that does not obviously break the main check lines. Compare preprocessor spelling across files when auditing coverage quality.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcvt.c`
Purpose: broad conversion test matrix for MVE FP/int conversions: regular convert, masked `_m`, undefined-inactive `_x`, fixed-point scaled `_n`, narrow/widen half<->single conversions, and strict-vs-nonstrict floating-point behavior.

Important symbols/configuration: four `RUN` lines cover normal and `POLYMORPHIC` builds, plus strict FP mode via `-frounding-math -fexperimental-strict-floating-point`. `CHECK-NOSTRICT` expects generic IR ops like `sitofp`, `uitofp`, `fptosi`, `fptoui` where allowed; `CHECK-STRICT` expects target intrinsics such as `@llvm.arm.mve.vcvt.fp.int.*` or `@llvm.arm.mve.vcvt.int.fp.*` with attributes. Fixed-point scaled forms use `@llvm.arm.mve.vcvt.fix.*`; narrow/widen use `@llvm.arm.mve.vcvt.narrow*` and `@llvm.arm.mve.vcvt.widen*`. Predicated forms always go through `pred.i2v`.

Dependencies: `arm_mve.h`; generic LLVM cast ops; multiple MVE conversion intrinsics; strict-FP function attributes referenced through `[[ATTR2]]`.

Integration role: this is a key conformance file for front-end floating-point semantics, ensuring Clang changes lowering strategy under strict FP flags while keeping MVE ABI-compatible intrinsics for predicated and scaled conversions.

Risks: high complexity and mixed generic/target-specific expectations make this file sensitive to optimizer, strict-FP, and header overloading changes. Immediate scale values like `1`, `2`, `3`, `32` are semantically important and easy to regress.

Study notes: best file in this set for learning Clang’s strict-FP contract. The visible tail marker notes autogenerated prefix handling, which implies the check set is machine-maintained and broad enough to avoid manual drift.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vcvt_anpm.c`
Purpose: tests alternative rounding-mode conversion intrinsics from FP to integer: away (`vcvta`), minus infinity (`vcvtm`), nearest (`vcvtn`), plus infinity (`vcvtp`), each in signed/unsigned, `f16`/`f32`, plus `_m` and `_x` predicated variants.

Important symbols/configuration: `+mve.fp`, hard float ABI, and polymorphic test mode for `_m` wrappers. Plain forms lower to distinct target intrinsics `@llvm.arm.mve.vcvta.*`, `vcvtm.*`, `vcvtn.*`, `vcvtp.*`; signedness is encoded as immediate `i32 0/1`. Predicated merge forms pass `inactive`; `_x` forms pass `undef`.

Dependencies: `arm_mve.h`; predicate conversion helpers; MVE conversion intrinsics specialized by rounding mode.

Integration role: verifies Clang preserves the exact rounding-mode opcode family rather than approximating with generic casts, which matters for instruction selection and architectural semantics.

Risks: the main risk is mixing up signedness or rounding-mode immediates, since the test matrix is structurally repetitive. `_x` coverage exists mostly as typed forms in the visible source rather than overloaded ones.

Study notes: use this alongside `vcvt.c`: `vcvt.c` covers default/scaled conversion semantics; this file isolates architecturally distinct rounding instructions.

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vector-shift-imm-dyadic.c`
Purpose: very large matrix for dyadic vector shift/insert/narrow intrinsics with immediate shifts: narrowing shifts (`vshrnbq`, `vshrntq` and rounded/saturating/unsigned combinations), and insert shifts (`vsliq`, `vsriq`), including predicated `_m` variants and overloaded `POLYMORPHIC` forms.

Important symbols/configuration: `+mve.fp` test mode, though visible ops are integer. The core lowering target is `@llvm.arm.mve.vshrn.*` / `.predicated.*` for all narrowing families, with multiple control immediates encoding saturation, rounding, signedness, unsigned-result, and bottom/top-half destination selection. `vsliq*` and `vsriq*` lower to dedicated `@llvm.arm.mve.vsli.*` / `vsri.*` intrinsics and predicated variants. Shift counts are compile-time constants chosen to hit different legal ranges.

Dependencies: `arm_mve.h`; MVE narrowing/insert intrinsics; predicate conversion helpers.

Integration role: validates Clang’s immediate encoding for a dense family of closely related MVE instructions where the public intrinsic names differ only by small semantic flags, and ensures overloaded wrappers preserve those flags.

Risks: highest copy-paste risk in the set. The ABI is compacted into several boolean/immediate fields inside `vshrn`, so a single wrong flag can still look superficially plausible. Since all tests are O0 IR checks, they mainly guard front-end lowering, not later instruction selection.

Study notes: this file is the clearest visible example of MVE intrinsic family compression in LLVM IR: many C intrinsic names map onto one backend intrinsic plus flag bits. When studying, group by semantic axes: bottom/top half, signed/unsigned source, saturating, rounding, signed-to-unsigned narrowing.
