## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-intrinsics.c` (chunk)

Purpose: this chunk is a `clang` CodeGen regression test for AArch64 NEON intrinsics. Each small `test_*` wrapper calls one ACLE intrinsic, and the preceding `// CHECK-*` lines assert the exact LLVM IR shape Clang should emit.

Important symbols and coverage:
- Saturating/scalar ops: `vqnegh_s16`, `vqnegs_s32`, `vqnegd_s64`, `vuqadd*`, `vsqadd*`, `vqdmlal*`, `vqdmlsl*`, `vqdmull*`.
- Narrowing/saturating shift ops: `vqmovun*`, `vqmovn*`, `vqshl*`, `vqshlu*`, `vqshrn*`, `vqrshrn*`, `vqshrun*`, `vqrshrun*`.
- Compare ops: `vceq*`, `vcge*`, `vcgt*`, `vcle*`, `vclt*`, plus absolute compares `vcage*`, `vcagt*`, `vcale*`, `vcalt*`.
- Shift-insert/shift-accumulate: `vsra*`, `vsri*`, `vsli*`.
- Reinterpret family: a very large matrix of `vreinterpret*`/`vreinterpretq*` across signed, unsigned, float, and polynomial vector types.
- FP64 and 64-bit lane support: arithmetic (`vadd_f64`, `vmul_f64`, `vdiv_f64`, `vmla_f64`, `vfma_f64`), abs/neg, reciprocal/rsqrt estimate and step ops, rounding ops, and scalar/vector conversion ops.
- Reductions/pairwise ops: `vmaxnmv*`, `vpaddq_*`, `vpaddd_u64`.

Dependencies visible in the chunk:
- Clang’s AArch64 NEON builtin lowering, expressed through LLVM intrinsics such as `llvm.aarch64.neon.sqneg`, `suqadd`, `usqadd`, `sqdmull`, `sqxtn`, `sqxtun`, `sqshl`, `sqshrn`, `uqrshrn`, `vsri`, `vsli`, `frecpe`, `frsqrte`, `facge`, `facgt`, and `fcvt*`.
- Generic LLVM IR ops and intrinsics also matter here: `bitcast`, `insertelement`, `extractelement`, `fcmp`, `sext`, `llvm.fma`, `llvm.fabs`, `llvm.roundeven`, `llvm.ceil`, `llvm.floor`, `llvm.trunc`, and `llvm.vector.reduce.add`.
- The tests depend on FileCheck-style exact sequencing via `CHECK-LABEL` and dense `CHECK-NEXT` chains.

Integration role:
- This file sits at the frontend/backend boundary: it proves specific NEON C intrinsics lower to the intended LLVM IR on AArch64.
- It also documents lowering conventions, especially where scalar ACLE intrinsics are implemented via vector IR with lane-0 insert/extract, or where scalar FP64 NEON values are modeled as `<1 x double>`/`<1 x i64>`.

Risks:
- The test is intentionally brittle: many checks lock in exact IR structure, including extra `bitcast`/`insertelement` scaffolding, not just semantic equivalence.
- Scalar forms often route through vector intrinsics; backend or canonicalization changes could break tests without changing behavior.
- Immediate edge cases are encoded explicitly, e.g. `vsrad_n_u64(..., 64)` checking that the result is just `a`, so off-by-one handling in immediates is a regression risk.
- The reinterpret matrix is huge and repetitive; missing one variant or changing type legalization for one family could create isolated failures that are easy to overlook conceptually.

Study notes:
- Scalar compare intrinsics on `f32`/`f64` are verified as ordered `fcmp` plus `sext` to all-ones/all-zeros integer results.
- Many scalar saturating/narrowing intrinsics are implemented by inserting into a vector, calling a vector intrinsic, then extracting lane 0.
- `vreinterpret*` tests are pure representation-preserving checks: mostly `bitcast`, sometimes identity when source/target IR type already matches.
- FP64 NEON scalar wrappers frequently require extra packing/unpacking through `<1 x i64>` before calling LLVM intrinsics; that pattern is a recurring lowering detail worth remembering.
- Pairwise and reduction cases show when Clang prefers target intrinsics (`addp`, `fmaxnmv`) versus generic reduction IR (`llvm.vector.reduce.add`).
