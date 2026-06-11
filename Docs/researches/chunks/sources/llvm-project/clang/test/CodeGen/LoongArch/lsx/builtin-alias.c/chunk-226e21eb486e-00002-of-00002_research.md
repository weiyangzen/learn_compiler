## `sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/builtin-alias.c`

Purpose: this chunk is a Clang CodeGen test for LoongArch LSX builtin aliases. Each small C wrapper calls one `__lsx_*` builtin, and adjacent `// CHECK-*` directives assert the emitted LLVM IR calls the expected `@llvm.loongarch.lsx.*` intrinsic with correct vector type coercions, immediates, pointer/index widths, and return bitcasts.

Important symbols and patterns:
- Multiply-add widening aliases: `vmaddwod_*`, `vmaddwev_*`, including signed, unsigned, and mixed signedness forms such as `vmaddwev_d_wu_w`, `vmaddwod_h_bu_b`, `vmaddwev_q_du_d`.
- Rotate/add/sub/load/store/mask/extend aliases: `vrotr_*`, `vrotri_*`, `vadd_q`, `vsub_q`, `vldrepl_*`, `vmskgez_b`, `vmsknz_b`, `vexth_*`, `vextl_*`.
- Narrow/round/saturating shift aliases: `vsrlni_*`, `vsrlrni_*`, `vssrlni_*`, `vssrlrni_*`, `vsrani_*`, `vsrarni_*`, `vssrani_*`, `vssrarni_*`.
- Memory and permutation aliases: `vld`, `vst`, `vldx`, `vstx`, `vpermi_w`, `vshuf_b`, `vldi`, `vrepli_*`.
- Branch/test aliases returning `int`: `bnz_*`, `bz_*`.
- Floating compare aliases: many `vfcmp_*_{s,d}` wrappers mapping `v4f32`/`v2f64` inputs to integer mask vector results.
- Fixed immediates are commonly hardcoded as `1`; load-replicate offsets use element-size immediates `1`, `2`, `4`, `8`. `vld`/`vst` use `i32` immediate offsets, while `vldx`/`vstx` use `i64` index operands.

Dependencies and configuration visible in the chunk:
- Relies on LSX vector typedefs such as `v16i8`, `v8i16`, `v4i32`, `v2i64`, unsigned variants, and floating vector types. Their definitions and headers are outside this chunk.
- Relies on Clang FileCheck syntax: `CHECK-LABEL`, `CHECK-NEXT`, temporary captures like `[[TMP0:%.*]]`, and coerced ABI parameters like `[[_1_COERCE:%.*]]`.
- Relies on LLVM LoongArch LSX intrinsic names being stable and exactly matched, for example `@llvm.loongarch.lsx.vfcmp.caf.d`.

Integration role: this is not runtime logic; it is compiler test coverage. It verifies that Clang lowers public LSX builtin aliases to the intended target intrinsics and preserves ABI-relevant vector representation through `i128` coercions at function boundaries.

Risks:
- The checks are brittle by design: small IR formatting or lowering changes can break `CHECK-NEXT` even if semantics remain correct.
- Type mismatches are easy to introduce because signed and unsigned C vector typedefs often lower to the same LLVM integer vector type; the intrinsic suffix is what preserves semantic intent.
- Immediate operand width matters for memory/index intrinsics; confusing `i32` and `i64` would be ABI/codegen-significant.
- This chunk begins mid-file, so test run lines, includes, typedefs, target flags, and earlier alias coverage are not visible here.

Study notes:
- Read each wrapper as a one-to-one alias contract: C function name -> `__lsx_*` builtin -> `@llvm.loongarch.lsx.*` intrinsic.
- The repeated `bitcast i128` pattern reflects how 128-bit LSX vectors are passed through the C ABI in generated IR.
- Floating compares return integer vector masks, not floating vectors.
- The most useful audit approach is suffix-by-suffix comparison: wrapper name, builtin name, intrinsic name, argument vector widths, result vector width, and immediate constants.
