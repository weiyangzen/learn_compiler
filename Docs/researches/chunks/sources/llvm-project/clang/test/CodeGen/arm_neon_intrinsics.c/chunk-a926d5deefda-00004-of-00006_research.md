## `sources/llvm-project/clang/test/CodeGen/arm_neon_intrinsics.c`

Partial chunk of a Clang CodeGen regression test for ARM NEON C intrinsics. The visible code consists of many small wrapper functions named `test_<intrinsic>` that call a single NEON intrinsic and pair it with `FileCheck` expectations for generated LLVM IR.

Purpose: verify that Clang lowers ARM NEON intrinsics to the expected LLVM IR operations and ARM NEON LLVM intrinsics. This chunk covers saturating/rounding shifts, saturating subtracts, narrowing high-half operations, reciprocal/rsqrt estimate helpers, reinterpret casts, byte/halfword/word reversal shuffles, lane insertion, and regular vector shifts.

Important symbols and patterns:
- `test_vqrdmulh*_n_*`: scalar lane replicated with `insertelement`, then lowered to `@llvm.arm.neon.vqrdmulh.*`.
- `test_vqrshl*`, `test_vqshl*`, `test_vrshl*`, `test_vshl*`: vector shift families using signed/unsigned variants such as `vqrshifts`, `vqrshiftu`, `vqshifts`, `vqshiftu`, `vrshifts`, `vrshiftu`, `vshifts`, and `vshiftu`.
- `test_vqrshrn*`, `test_vqshrn*`, `test_vrshrn*`, `test_vqshrun*`: narrowing shift tests, usually passing negative splat shift counts such as `splat (i16 -1)` for right shifts.
- `test_vqsub*`: saturating subtraction lowers to generic LLVM intrinsics `@llvm.ssub.sat.*` or `@llvm.usub.sat.*`.
- `test_vraddhn*`, `test_vrsubhn*`: rounded add/subtract high-narrow operations lowering to `@llvm.arm.neon.vraddhn.*` and `@llvm.arm.neon.vrsubhn.*`.
- `test_vrecpe*`, `test_vrecps*`, `test_vrsqrte*`, `test_vrsqrts*`: reciprocal and reciprocal-square-root estimate/step intrinsics.
- `test_vreinterpret*` / `test_vreinterpretq*`: large matrix of bitcast-only reinterpret conversions among signed, unsigned, polynomial, half, and float vector types.
- `test_vrev16*`, `test_vrev32*`, `test_vrev64*`: expected to lower directly to `shufflevector` masks.
- `test_vset_lane*` / `test_vsetq_lane*`: expected to lower to `insertelement` at fixed lane indices.

Dependencies visible in the chunk:
- ARM NEON typedefs and intrinsics such as `int8x8_t`, `uint16x8_t`, `float16x4_t`, `poly8x16_t`, `vqshlq_s32`, `vreinterpretq_f32_u8`, etc., presumably from NEON headers included earlier in the file.
- LLVM IR intrinsic names embedded in `CHECK` lines.
- `FileCheck` syntax: `CHECK-LABEL`, `CHECK-SAME`, `CHECK-NEXT`, and named captures like `[[A:%.*]]`.
- Test attribute placeholder `#[[ATTR0]]`, defined outside this chunk.

Integration role: this file anchors Clang’s ARM NEON frontend lowering behavior. The C wrappers exercise builtin/intrinsic selection, while the adjacent `CHECK` blocks lock down exact emitted LLVM IR shape for downstream LLVM code generation.

Risks and brittleness:
- Checks are highly sensitive to IR formatting and harmless cast cleanup changes, especially repeated `bitcast <N x T> ... to <M x i8>` patterns.
- `CHECK-NEXT` makes instruction ordering strict; optimizer or CodeGen cleanup can cause broad churn.
- Some 64-bit single-lane vector cases use scalar `i64` bitcasts followed by `insertelement <1 x i64> undef`; this is ABI/IR-shape-sensitive.
- Half-precision lane insertion tests take `float16_t *` and load `half`, so pointer parameter lowering and alignment are part of the expected contract.
- Reinterpret tests deliberately distinguish no-op same-width returns from explicit bitcasts; simplifying either side may break expectations.

Study notes:
- The intrinsic naming convention is systematic: suffixes encode vector width and element type, e.g. `.v8i16`, `.v4i32`, `.v2f32`.
- Signed vs unsigned behavior is often represented only by selecting different LLVM intrinsic names, not by changing vector IR element types.
- Fixed right shifts are encoded as negative splat shift vectors.
- Reversal intrinsics are useful examples of NEON operations represented as pure `shufflevector` masks rather than target-specific calls.
- This chunk is a good map from ARM NEON C API names to Clang’s expected LLVM IR lowering for many arithmetic, shift, reinterpret, and lane-manipulation operations.
