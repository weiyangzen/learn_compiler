## `sources/llvm-project/clang/test/CodeGen/arm_neon_intrinsics.c`

This chunk is a Clang CodeGen test for ARM NEON ACLE intrinsics. Each `test_*` C function is a thin wrapper around one NEON intrinsic, with adjacent `// CHECK-*` FileCheck expectations for the LLVM IR Clang should emit.

Important symbols and behavior covered:

- Shift intrinsics:
  - `test_vshll_n_*` checks widening left shifts: signed forms use `sext`, unsigned forms use `zext`, then `shl`.
  - `test_vshl_n_*` / `test_vshlq_n_*` check non-widening left shifts lower directly to vector `shl`.
  - `test_vshrn_n_*` checks narrowing right shifts: signed uses `ashr`, unsigned uses `lshr`, then `trunc`.
  - `test_vshr_n_*` / `test_vshrq_n_*` check right shifts: signed maps to `ashr`, unsigned to `lshr`.
  - `test_vsra_n_*` / `test_vsraq_n_*` check shift-right-and-accumulate: shift `b`, then `add` to `a`.

- Shift insert intrinsics:
  - `test_vsli_n_*` / `test_vsliq_n_*` call `@llvm.arm.neon.vshiftins.*` with positive immediate splats.
  - `test_vsri_n_*` / `test_vsriq_n_*` use the same LLVM intrinsic with negative splat immediates, visible as `splat (i8 -1)`, `splat (i16 -1)`, etc.
  - Signed, unsigned, and polynomial vector forms are all represented.

- Store intrinsics:
  - `test_vst1*` checks vector stores via `@llvm.arm.neon.vst1.p0.*`, plus lane stores using `extractelement`, scalar `store`, or `vst1` for some 64-bit lane cases.
  - `test_vst2*`, `test_vst3*`, and `test_vst4*` check structured stores and lane structured stores via `@llvm.arm.neon.vst2.p0.*`, `vst3`, `vst4`, and `vst{2,3,4}lane`.
  - Alignment/immediate operands are asserted explicitly: byte stores use `i32 1`, halfword/half use `i32 2`, word/float and 64-bit visible calls often use `i32 4`.

Dependencies and integration role:

- The visible code depends on NEON vector typedefs and intrinsics such as `int8x8_t`, `uint32x4x2_t`, `float16x8_t`, `poly16x8x4_t`, `vst4q_f32`, etc.
- The `CHECK` comments are consumed by LLVM FileCheck as part of Clang’s CodeGen test suite.
- LLVM ARM NEON backend IR intrinsics are part of the tested ABI/codegen contract: `@llvm.arm.neon.vshiftins.*`, `@llvm.arm.neon.vst1.*`, `vst2.*`, `vst3.*`, and `vst4.*`.

Risks and study notes:

- The test is highly sensitive to exact IR shape: redundant-looking `bitcast` chains and ABI coercions like `[4 x i64]`, `[6 x i64]`, `[8 x i64]` are intentional checked output.
- Structured vector aggregate parameters are coerced into integer arrays, then reconstructed with `extractvalue`, `insertelement`, and `bitcast`; changes to ABI lowering or IR canonicalization can break these checks.
- Signedness matters most in shift tests: `ashr` vs `lshr`, `sext` vs `zext`.
- The provided chunk starts and ends mid-file, so run lines, includes, attributes, and trailing `test_vst4_lane_u32` expectations are outside this view.
