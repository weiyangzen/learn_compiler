## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-intrinsics.c`

This chunk is a Clang AArch64 NEON codegen test. Each small `test_*` C function wraps one ARM NEON intrinsic, and the preceding `// CHECK-*` comments assert the exact LLVM IR emitted for that wrapper.

Purpose: validate lowering of many NEON intrinsics into LLVM IR operations or AArch64-specific LLVM intrinsics. The visible chunk covers shift/insert intrinsics, narrowing and widening shifts, widening add/subtract, high-half variants, absolute-difference accumulate, widening multiply accumulate/subtract, saturating/doubling multiply, scalar saturating arithmetic, reciprocal/sqrt estimates, scalar/vector reductions, conversion intrinsics, and simple `vld1` loads.

Important symbols and patterns:
- Shift insert: `vsri*_n_*`, `vsli*_n_*` lower to `@llvm.aarch64.neon.vsri.*` / `vsli.*`.
- Saturating and rounding narrow: `vqshrun`, `vqrshrun`, `vqshrn`, `vqrshrn`, `vrshrn` lower to `sqshrun`, `sqrshrun`, `sqshrn`, `uqshrn`, `sqrshrn`, `uqrshrn`, or `rshrn` intrinsics.
- Widening operations: `vshll`, `vmovl`, `vaddl`, `vaddw`, `vsubl`, `vsubw` are often checked as IR `sext`/`zext` plus `add`, `sub`, or `shl`.
- “High” variants use `shufflevector` to select the upper half before widening or combining.
- Narrow high-half forms combine the existing low result with new narrowed lanes using `shufflevector`.
- Multiply-long families use `@llvm.aarch64.neon.smull.*`, `umull.*`, and `sqdmull.*`; saturating accumulate/subtract uses `sqadd.*` / `sqsub.*`.
- Scalar saturating ops often build a one-lane value inside a vector with `insertelement`, call a vector intrinsic, then `extractelement`.
- Loads such as `vld1q_u8`, `vld1_f32`, `vld1_p16`, `vld1_mf8` check direct LLVM vector loads with expected element alignment.

Dependencies visible in the chunk are NEON C types/intrinsics such as `int8x8_t`, `uint64x2_t`, `float64x1_t`, `poly16x8_t`, `mfloat8x16_t`, and LLVM FileCheck directives. The expected IR depends heavily on named LLVM AArch64 NEON intrinsics and exact vector IR syntax.

Integration role: this is regression coverage for Clang’s ARM NEON builtin lowering and ABI-facing vector type handling. It verifies not just semantic operation choice, but emitted IR shapes, lane widths, signedness, immediate arguments, scalar/vector ABI forms, and memory alignment for load intrinsics.

Risks:
- Very brittle to benign IR canonicalization changes, especially around temporary `bitcast`s, `shufflevector`, and scalar-vector wrapping.
- Immediate shift values are part of the contract; wrong constants like `3`, `9`, `15`, `19`, `32` would silently test different instruction encodings.
- Signed/unsigned variants frequently share C return widths but must lower to different intrinsics or `sext`/`zext`; copy-paste mistakes are easy.
- High-half variants are especially error-prone because lane indices must match vector width exactly.
- Load tests encode ABI-relevant alignment expectations, so type or pointer lowering changes can affect many checks.

Study notes: read each block as “C intrinsic wrapper + expected LLVM IR lowering.” The most useful thing to track is whether an intrinsic lowers to generic IR (`add`, `sub`, `lshr`, `trunc`, `sext`, `zext`, `load`) or to an AArch64-specific LLVM intrinsic. This chunk is test code, not implementation, but it is a compact map of Clang’s intended NEON IR surface for these operations.
