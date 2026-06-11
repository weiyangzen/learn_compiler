## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-2velem.c`

Purpose: this chunk is a Clang CodeGen regression test for AArch64 NEON scalar/vector-element intrinsics. Each small `test_*` wrapper calls one arm_neon intrinsic, and adjacent `// CHECK-*` directives assert the generated LLVM IR shape.

Important symbols tested:
- Floating fused multiply/add-subtract by scalar: `vfma_n_f32`, `vfma_n_f64`, `vfmaq_n_f32`, `vfms_n_f32`, `vfms_n_f64`, `vfmsq_n_f32`.
- Plain multiply by scalar: `vmul_n_*`, `vmulq_n_*` for signed/unsigned 16/32-bit lanes.
- Widening multiply: `vmull_n_s16/s32/u16/u32`.
- Saturating doubling multiply families: `vqdmull_n_*`, `vqdmulh_n/q_n_*`, `vqrdmulh_n/q_n_*`.
- Multiply-accumulate/subtract by scalar: `vmla_n/q_*`, `vmls_n/q_*`.
- Widening accumulate/subtract: `vmlal_n_*`, `vmlsl_n_*`, plus saturating `vqdmlal_n_*`, `vqdmlsl_n_*`.
- Lane and laneq variants for `vmla`, `vmls`, `vqdmlal`, `vqdmlsl`, `vqdmulh`, and `vqrdmulh`, including lane `0` and maximum lane cases such as `3` for `i32x4` and `7` for `i16x8`.
- High-half laneq forms: `vqdmlal_high_laneq_*`, `vqdmlsl_high_laneq_*`, which explicitly check high-lane extraction via `shufflevector`.

Dependencies and generated IR expectations:
- Depends on AArch64 NEON type aliases and intrinsic declarations from the surrounding test file context, not visible in this chunk.
- Expected IR uses LLVM vector operations such as `insertelement`, `shufflevector`, `mul`, `add`, `sub`, `fneg`, and `bitcast`.
- Backend-specific lowering is asserted through LLVM intrinsics:
  - `@llvm.fma.v2f32`, `@llvm.fma.v1f64`, `@llvm.fma.v4f32`
  - `@llvm.aarch64.neon.smull.*`, `umull.*`
  - `@llvm.aarch64.neon.sqdmull.*`
  - `@llvm.aarch64.neon.sqdmulh.*`, `sqrdmulh.*`
  - `@llvm.aarch64.neon.sqadd.*`, `sqsub.*`
  - laneq-specific intrinsics such as `@llvm.aarch64.neon.sqdmulh.laneq.v4i16.v8i16`.

Integration role: this is a FileCheck-based ABI/codegen guard. It verifies Clang’s NEON intrinsic frontend emits the expected LLVM IR forms before later AArch64 instruction selection. The scalar-operand tests ensure scalar values are splatted correctly; lane tests ensure immediate lane indices become constant shuffle masks or lane intrinsic immediates; high-half tests ensure the upper half of input vectors is selected before widening/saturating operations.

Risks:
- These checks are very IR-shape-sensitive. Harmless canonicalization changes, different bitcast cleanup, or alternate splat formation could break the test even if final machine code remains correct.
- Saturating operations rely on exact intrinsic selection; accidentally lowering through plain arithmetic would lose saturation semantics.
- Lane immediates are boundary-sensitive. The chunk intentionally checks lane `0` and high valid lane values, so off-by-one validation or mask generation bugs would be caught.
- Floating `vfms` is checked as `fneg` plus `llvm.fma`; changes to FMA contraction or negation placement may affect these expectations.

Study notes:
- `_n` forms generally build a vector splat from a scalar using repeated `insertelement`.
- `_lane`/`_laneq` forms either splat a selected vector lane via `shufflevector` or call a lane-specific AArch64 intrinsic with an immediate lane operand.
- `q` suffix denotes wider vector variants; `high` variants first select the upper half of the input vector.
- `vqdmlal`/`vqdmlsl` combine saturating doubling widening multiply with saturating add/sub, visible as `sqdmull` followed by `sqadd` or `sqsub`.
