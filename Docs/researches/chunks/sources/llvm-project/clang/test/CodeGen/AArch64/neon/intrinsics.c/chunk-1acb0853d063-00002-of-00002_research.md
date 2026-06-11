## `sources/llvm-project/clang/test/CodeGen/AArch64/neon/intrinsics.c`

Partial Clang codegen test chunk for AArch64 NEON reduction intrinsics. The visible functions verify that C NEON builtins lower to the expected CIR and LLVM IR intrinsics for vector add-long-across-lanes operations.

Important symbols:

- `test_vaddlvq_s16(int16x8_t a) -> int32_t`
  - Expects signed lowering to `aarch64.neon.saddlv`.
  - LLVM intrinsic: `@llvm.aarch64.neon.saddlv.i32.v8i16`.

- `test_vaddlvq_s32(int32x4_t a) -> int64_t`
  - Signed widening lane sum.
  - LLVM intrinsic: `@llvm.aarch64.neon.saddlv.i64.v4i32`.

- `test_vaddlvq_u8(uint8x16_t a) -> uint16_t`
  - Unsigned lowering to `aarch64.neon.uaddlv`.
  - CIR expects an intrinsic result as `!u32i`, then integral cast to `!u16i`.
  - LLVM expects call returning `i32`, followed by `trunc i32` to `i16`.

- `test_vaddlvq_u16(uint16x8_t a) -> uint32_t`
  - Unsigned widening sum.
  - LLVM intrinsic: `@llvm.aarch64.neon.uaddlv.i32.v8i16`.

- `test_vaddlvq_u32(uint32x4_t a) -> uint64_t`
  - Unsigned widening sum.
  - LLVM intrinsic: `@llvm.aarch64.neon.uaddlv.i64.v4i32`.

Dependencies visible in the chunk are AArch64 NEON vector typedefs such as `int16x8_t`, `int32x4_t`, `uint8x16_t`, `uint16x8_t`, `uint32x4_t`, and intrinsic declarations such as `vaddlvq_s16`, `vaddlvq_s32`, `vaddlvq_u8`, `vaddlvq_u16`, and `vaddlvq_u32`. The test also depends on FileCheck-style prefixes `LLVM` and `CIR`.

Integration role: this chunk guards Clang’s lowering path for NEON `vaddlvq_*` intrinsics into both CIR intrinsic calls and LLVM AArch64 target intrinsics. It is ABI/binary-tooling relevant because incorrect signedness, vector lane type, result width, or truncation behavior would change generated IR and potentially emitted machine code semantics.

Risks and study notes:

- Signed and unsigned variants must map to `saddlv` vs `uaddlv`; mixing them would silently change arithmetic semantics.
- Return widths are important: `u8` visibly lowers through a wider `i32` intrinsic result and truncates to `i16`.
- Check labels differ between LLVM and CIR comments, e.g. `LLVM-LABEL: @test_*` while `CIR-LABEL` names omit `test_`; this appears intentional in the visible test expectations.
- The chunk is partial, so file-level includes, run lines, target features, and earlier/later intrinsic coverage are not visible here.
