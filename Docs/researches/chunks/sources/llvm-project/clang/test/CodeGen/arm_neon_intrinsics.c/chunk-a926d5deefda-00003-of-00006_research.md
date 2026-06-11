## `sources/llvm-project/clang/test/CodeGen/arm_neon_intrinsics.c`

This chunk is a mid-file slice of Clang’s ARM NEON codegen test suite. Its purpose is not runtime behavior testing, but verifying that ACLE NEON intrinsics lower to the expected LLVM IR patterns and ARM-specific LLVM intrinsics. Each `test_*` wrapper calls one NEON intrinsic, and adjacent `// CHECK-*` directives assert the generated IR shape.

Important visible symbols are the many `test_*` functions grouped by intrinsic family: `vmaxq_*`, `vmin*`, `vmla*`/`vmls*`, widening multiply-accumulate/subtract (`vmlal*`, `vmlsl*`), move/widen/narrow/broadcast (`vmovl*`, `vmovn*`, `vmov*_n*`), multiply (`vmul*`, `vmull*`), bitwise ops (`vmvn*`, `vorn*`, `vorr*`), pairwise ops (`vpadal*`, `vpadd*`, `vpaddl*`, `vpmax*`, `vpmin*`), and saturating/doubling arithmetic (`vqabs*`, `vqadd*`, `vqdmlal*`, `vqdmlsl*`, `vqdmulh*`, `vqrdmulh*`, `vqdmull*`). The expected IR shows several lowering styles:
- direct LLVM IR ops for simple cases: `mul`, `add`, `sub`, `or`, `xor`, `fneg`, `fmul`, `fadd`, `fsub`, `sext`, `zext`, `trunc`
- ARM-target intrinsics for NEON-specific semantics: `@llvm.arm.neon.*`
- generic saturating intrinsics when semantics are target-independent enough: `@llvm.sadd.sat.*`, `@llvm.uadd.sat.*`, `@llvm.ssub.sat.*`
- lane and scalar forms expanded via `shufflevector` or repeated `insertelement`
- many `bitcast` round-trips, which are part of the expected ABI/type-lowering shape rather than algorithmic logic

Dependencies visible in the chunk are the NEON vector typedefs (`int8x8_t`, `uint32x4_t`, `float32x4_t`, `poly8x16_t`, `float16x8_t`, etc.), ACLE intrinsic declarations from the included ARM NEON headers, and LLVM’s `FileCheck`-style test harness conventions (`CHECK-LABEL`, `CHECK-NEXT`, placeholder captures like `[[TMP0:%.*]]`). The file integrates into Clang’s `CodeGen` regression coverage: it checks that frontend intrinsic builtins map correctly into LLVM IR, including signed vs unsigned behavior, widening/narrowing, polynomial multiply, scalar broadcast, and saturating arithmetic.

Main risks in this area are regression fragility and semantic drift. These checks are intentionally exacting, so benign backend/frontend refactors can break tests if the IR shape changes. Lane-index tests are especially sensitive because they depend on `shufflevector` masks. Saturating and doubling-multiply families are high-risk because signedness and overflow rules are easy to mis-lower; the presence of both ARM-specific intrinsics and generic saturation intrinsics suggests deliberate coverage of those boundaries. The `float16` broadcast cases also indicate ABI-sensitive handling through pointer loads rather than immediate scalar values.

Study notes:
- Treat each wrapper as a one-case specification for how one ACLE intrinsic should lower.
- The chunk shows a progression from simple arithmetic intrinsics to widening/saturating forms; that progression is useful for understanding which operations Clang lowers directly and which require `@llvm.arm.neon.*`.
- Repeated `bitcast` scaffolding is part of the expected contract here, especially for non-`i8` vector element widths.
- Lane and `_n` forms are a good place to compare scalar splat lowering (`insertelement`) versus lane extraction/broadcast (`shufflevector`).
- This chunk ends mid-test (`test_vqrdmulh_n_s16`), so coverage assessment should be limited to the families visible above.
