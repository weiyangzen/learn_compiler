## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_reinterpret.c`

Partial chunk of a Clang CodeGen test for AArch64 SVE ACLE `svreinterpret_*` intrinsics. The visible code checks that reinterpret operations lower to LLVM IR `bitcast` between scalable vector types, or to direct `ret` when source and destination IR element layouts are identical.

Important visible test functions include `test_svreinterpret_u8_*`, `test_svreinterpret_u16_*`, and the start of `test_svreinterpret_u32_*`. They cover reinterpretation from signed integer, unsigned integer, and floating SVE vector types: `svint8/16/32/64`, `svuint8/16/32/64`, `svfloat16/32/64`. Each function is written through macros:

- `TYPE(...)`: abstracts scalar SVE vector type versus tuple variant.
- `MODE_ATTR`: likely controls test mode attributes for tuple/scalar generation.
- `SVE_ACLE_FUNC(svreinterpret_u8,_s32)`-style macro: constructs the ACLE intrinsic spelling.

The FileCheck expectations validate several codegen modes:

- `CHECK`: C mode scalar SVE vector lowering.
- `TUPLE2`, `TUPLE3`, `TUPLE4`: tuple vector lowering as LLVM struct aggregates.
- `CPP-CHECK`, `CPP-TUPLE*`: C++ mangled entry points and equivalent IR checks.

The tuple checks are ABI-relevant: tuple arguments arrive as separate coerced scalable vectors such as `[[OP_COERCE0]]`, then are rebuilt using `insertvalue`; each lane-vector is extracted, optionally `bitcast`, and inserted into the destination tuple aggregate. This tests both intrinsic lowering and tuple aggregate ABI shape for scalable vectors.

Key IR patterns:

- Reinterpreting to `svuint8` produces `<vscale x 16 x i8>`.
- Reinterpreting to `svuint16` produces `<vscale x 8 x i16>`.
- Reinterpreting to `svuint32` produces `<vscale x 4 x i32>`.
- Float sources map through `half`, `float`, and `double`.
- Same-width/same-IR-type cases, e.g. `u8 <- u8`, `u16 <- s16`, `u16 <- u16`, `u32 <- s32`, return the operand without `bitcast`.

Dependencies are Clang’s SVE ACLE type definitions, the test harness macros defined outside this chunk, LLVM IR scalable vector support, and FileCheck. The file integrates into Clang’s AArch64 SVE codegen regression suite, guarding that `svreinterpret` remains a no-op bit reinterpretation rather than generating arithmetic, conversion, or memory traffic.

Risks and study notes: the test is highly repetitive and fragile by design because it checks exact IR instruction sequences, especially tuple `insertvalue`/`extractvalue` ordering. Any legitimate ABI or IR cleanup change may require broad check updates. When studying this chunk, focus on the invariant: scalar reinterpret is either `bitcast` or identity; tuple reinterpret applies that same operation element-by-element while preserving tuple order and aggregate shape.
