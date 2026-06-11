## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-intrinsics.c`

This chunk is a Clang CodeGen test for AArch64 NEON intrinsics. It pairs small C wrapper functions with `// CHECK-*` FileCheck expectations for generated LLVM IR, validating that NEON load/store and scalar helper intrinsics lower to the expected LLVM operations.

Important visible coverage:
- `vld1_*` from `void *`: validates unaligned vector loads with `align 1`.
- `vld2*`, `vld3*`, `vld4*`: validates interleaved structure loads lowering to `@llvm.aarch64.neon.ld2/ld3/ld4.*`, followed by `extractvalue` and `insertvalue` into NEON aggregate structs.
- `vst1*`, `vst2*`, `vst3*`, `vst4*`: validates scalar/vector stores and interleaved stores lowering to `store` or `@llvm.aarch64.neon.st2/st3/st4.*`.
- `vld1*_x2/_x3/_x4` and `vst1*_x2/_x3/_x4`: validates multi-register LD1/ST1 forms via `ld1x2`, `ld1x3`, `ld1x4`, `st1x2`, `st1x3`, `st1x4`.
- Scalar comparison helpers such as `vceqd_*`, `vcged_*`, `vcgtd_*`, `vcled_*`, `vcltd_*`, zero-compare variants, and `vtstd_*`: validates direct lowering to `icmp`, `and`, and sign-extension of `i1` to all-bits result masks.
- Scalar absolute/saturating operations: `vabsd_s64`, `vqabs*`, `vqneg*`, using LLVM AArch64 intrinsics like `@llvm.aarch64.neon.abs.i64`, `sqabs`, and `sqneg`.

Dependencies visible in the chunk are Clang’s AArch64 NEON intrinsic surface, NEON vector/aggregate typedefs such as `uint8x16x2_t`, `float64x1x4_t`, `mfloat8x16x4_t`, and LLVM IR intrinsics under `llvm.aarch64.neon.*`. The FileCheck patterns depend on exact IR spellings, vector element counts, aggregate coercions, alignment annotations, and ABI lowering details such as `[N x <...>] alignstack(8|16)` parameters.

Integration role: this is regression coverage for Clang’s AArch64 NEON CodeGen path. It protects ABI-sensitive lowering of NEON aggregate return values and arguments, memory alignment decisions, and mapping from C intrinsics to LLVM target intrinsics.

Risks and maintenance notes:
- The checks are intentionally brittle: benign IR canonicalization changes, ABI coercion changes, or extra/removed bitcasts can break the test.
- `mfloat8_t` is represented as `i8` vectors in IR here; changes to mf8 frontend representation would affect many checks.
- Floating-point and polynomial stores often include bitcast round-trips; these appear to test exact current lowering, not just semantic equivalence.
- The chunk is partial: it starts mid-file and ends during scalar saturating-negation coverage, so run lines, includes, attributes, and surrounding test context are not visible.

Study notes: when extending this file, mirror the existing pattern: one wrapper per intrinsic, a `CHECK-LABEL` for the function, exact expected LLVM intrinsic name and vector shape, then extraction/insertion or store checks matching the NEON aggregate arity. For scalar compare helpers, note that boolean NEON masks are checked as `sext i1` to integer mask values.
