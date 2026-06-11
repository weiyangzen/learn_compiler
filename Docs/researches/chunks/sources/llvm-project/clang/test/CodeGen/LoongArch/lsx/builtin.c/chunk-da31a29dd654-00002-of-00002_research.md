## `sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/builtin.c`

This chunk is a Clang CodeGen test for LoongArch LSX builtin lowering. Each visible C wrapper calls one `__builtin_lsx_*` builtin, and adjacent `// CHECK-*` lines assert the emitted LLVM IR calls the matching `@llvm.loongarch.lsx.*` intrinsic with the expected vector type, immediate type, return coercion, and ABI bitcasts.

Important visible symbol families:

- Widening multiply/add and half add/sub: `vmulwod_q_du_d`, `vhaddw_*`, `vhsubw_*`, `vmaddwev_*`, `vmaddwod_*`.
- Rotates and immediate rotates: `vrotr_{b,h,w,d}`, `vrotri_{b,h,w,d}`.
- Quadword arithmetic/extensions: `vadd_q`, `vsub_q`, `vextl_q_d`, `vextl_qu_du`, `vexth_*`.
- Loads/stores: `vldrepl_{b,h,w,d}`, `vld`, `vst`, `vldx`, `vstx`.
- Narrowing/rounding/saturating shifts: `vsrlni_*`, `vsrlrni_*`, `vssrlni_*`, `vssrlrni_*`, `vsrani_*`, `vsrarni_*`, `vssrani_*`, `vssrarni_*`, plus non-immediate `vssrlrn_*` and `vssrln_*`.
- Masks, branches, permutes, logical ops: `vmskgez_b`, `vmsknz_b`, `vpermi_w`, `vorn_v`, `vldi`.
- Floating comparisons: many `vfcmp_*_{s,d}` variants, mapping float/double vectors to integer mask vectors.
- Immediate replicate: `vrepli_{b,h,w,d}`.

Dependencies are entirely compiler-test-facing: LSX vector typedefs such as `v16i8`, `v8i16`, `v4i32`, `v2i64`, `v4f32`, `v2f64` are used but defined outside this chunk; the test depends on Clang recognizing `__builtin_lsx_*` names and lowering them to LLVM LoongArch LSX intrinsics. `FileCheck` assertions depend on exact IR shape, including opaque `ptr`, `tail call`, `CHECK-NEXT`, and coercion through `i128`.

The integration role is ABI and intrinsic-lowering coverage. The repeated pattern verifies that 128-bit LSX vector parameters are received as `i128`, bitcast to the appropriate LLVM vector type, passed to the exact intrinsic, then bitcast back to `i128` for vector returns. Store builtins instead lower to `void` intrinsic calls; branch-zero/nonzero builtins return `i32`; indexed load/store use `i64` offsets while simple/displacement loads use `i32` immediates.

Risks: the test is intentionally brittle to IR formatting and ABI-lowering changes because of `CHECK-NEXT`. It checks builtin-to-intrinsic wiring, not runtime semantics. Signed and unsigned vector typedefs often collapse to the same LLVM integer vector type, so correctness relies heavily on matching intrinsic names like `.du`, `.wu`, `.bu`, and mixed signed/unsigned suffixes. Immediate operands are only spot-checked with constant `1`, `2`, `4`, or `8`; boundary and invalid immediate diagnostics are not covered in this visible chunk.

Study notes: this file is best read as a catalog of expected Clang CodeGen mappings. For adding or reviewing LSX builtins, match the wrapper name, builtin name, intrinsic name, vector lane type, immediate width, and return bitcast pattern. Floating compare builtins are notable because their inputs are `<4 x float>` or `<2 x double>` but their results are integer mask vectors.
