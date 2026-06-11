## `sources/llvm-project/clang/test/CodeGen/arm_neon_intrinsics.c`

This chunk is a Clang CodeGen regression test for ARM NEON C intrinsics. Each small `test_*` function calls one NEON intrinsic, and the adjacent `// CHECK-*` directives assert the exact LLVM IR shape emitted by Clang.

Important covered intrinsic families:

- `vld1*_dup_*`: scalar load followed by vector splat via `insertelement` and `shufflevector`.
- `vld1*_lane_*`: scalar load into a fixed lane of an existing vector, usually `insertelement`; 64-bit quad-lane cases use `@llvm.arm.neon.vld1.v1i64.p0` plus shuffle assembly.
- `vld2`, `vld3`, `vld4`: structured interleaved loads lowering to LLVM ARM NEON intrinsics such as `@llvm.arm.neon.vld2.v16i8.p0`, returning LLVM aggregate values that are unpacked with `extractvalue`.
- `vld2lane`, `vld3lane`, `vld4lane`: lane-structured loads that take existing tuple vectors, reconstruct ABI-coerced arguments, call `@llvm.arm.neon.vldNlane.*`, then store aggregate results.
- `vmax_*` / `vmaxq_*`: signed, unsigned, and floating vector max lowering to `@llvm.arm.neon.vmaxs.*` or `@llvm.arm.neon.vmaxu.*`.

Visible symbols are all test entry points such as `test_vld1q_dup_s16`, `test_vld2q_u8`, `test_vld3_lane_f32`, `test_vld4q_lane_p16`, `test_vmax_s8`, and `test_vmaxq_s32`. They depend on ARM NEON typedefs like `uint8x16_t`, `int16x8x4_t`, `float32x2x3_t`, `poly16x4_t`, and scalar pointer types such as `uint16_t const *`.

The test is ABI-sensitive. Multi-vector return types are emitted as `sret` aggregate results with explicit alignment: 128-bit/q forms generally use `align 16`, while 64-bit/non-q forms use `align 8`. Tuple arguments for lane loads are often coerced into `[2 x i64]`, `[3 x i64]`, `[4 x i64]`, `[6 x i64]`, or `[8 x i64]`, then rebuilt through `extractvalue`, `insertelement`, and `bitcast` before calling the NEON LLVM intrinsic.

Alignment constants passed to load intrinsics are part of the expected behavior: byte lanes use `i32 1`, halfword lanes `i32 2`, word lanes `i32 4`; visible `i64` scalar loads often use `align 4`. Lane immediates deliberately target high valid lanes, such as `15`, `7`, `3`, or `1`, depending on vector width.

Integration role: this file checks Clang’s ARM NEON builtin lowering into LLVM IR, including vector type preservation, tuple layout, lane index handling, aggregate ABI lowering, and mapping from C intrinsic names to LLVM ARM NEON intrinsics.

Risks and maintenance notes:

- The checks are intentionally brittle: optimizer, ABI, or IR canonicalization changes can require many updates.
- Extra `bitcast` chains are part of the expected IR here; removing or canonicalizing them elsewhere may break this test.
- Tuple return/argument coercion is easy to regress because it mixes frontend ABI lowering with NEON intrinsic lowering.
- The provided chunk ends mid-check at `test_vmaxq_u8`, so later max coverage is not visible here.

Study notes: read each test as “C intrinsic call -> expected LLVM IR pattern.” The most important patterns are scalar load plus splat for `dup`, scalar lane insertion for `lane`, LLVM aggregate extraction/storage for `vld2/3/4`, and direct NEON LLVM intrinsic calls for arithmetic operations like `vmax`.
