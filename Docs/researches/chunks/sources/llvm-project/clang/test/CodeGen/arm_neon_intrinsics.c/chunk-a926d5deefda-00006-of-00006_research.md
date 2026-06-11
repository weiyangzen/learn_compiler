## `sources/llvm-project/clang/test/CodeGen/arm_neon_intrinsics.c`

This chunk is a Clang CodeGen regression-test slice for ARM NEON ACLE intrinsics. It consists of small wrapper functions named `test_<intrinsic>` plus `// CHECK` directives that assert the emitted LLVM IR shape.

Important visible coverage includes:

- `vst4_lane_*`: lane stores for 4-vector structures across unsigned, signed, float16/float32, and polynomial element types. The checks validate coercion from `[4 x i64]`, vector bitcasts, and calls to `@llvm.arm.neon.vst4lane.*` with fixed lane indices and element byte sizes.
- `vsub*`: normal vector subtraction for signed/unsigned integer and float vectors. Integer forms lower to `sub`; float forms lower to `fsub`.
- `vsubhn_*`: subtract-high-narrow forms. The expected IR subtracts wider vectors, logically shifts right by half the source width, then truncates to the narrow result.
- `vsubl_*` / `vsubw_*`: widening subtract forms. Signed variants use `sext`; unsigned variants use `zext`; then perform wide `sub`.
- `vtbl*` / `vtbx*`: table lookup and table extension intrinsics. These lower to target intrinsics such as `@llvm.arm.neon.vtbl1`, `vtbl2`, `vtbx4`, with multi-vector table operands unpacked from `[N x i64]` ABI coercions.
- `vtrn*`, `vuzp*`, `vzip*`: transpose, unzip, and zip operations for 64-bit and 128-bit NEON vectors. These mostly lower to `shufflevector` masks and store two result vectors through an `sret` aggregate pointer.
- `vtst*`: vector test operations. These lower to bitwise `and`, compare-not-equal against zero, then sign-extend the boolean mask to all-ones/all-zero integer lanes.

The file depends on Clang’s test harness and FileCheck-style directives. The source-visible dependencies are ARM NEON vector typedefs and intrinsic names such as `int8x8_t`, `uint8x16x2_t`, `float32x4_t`, `poly16x8_t`, `vzipq_u16`, and `vtstq_p16`, which are presumably provided by the included NEON headers outside this chunk.

Integration role: this is not runtime logic; it is ABI and IR-lowering coverage. It verifies that Clang emits stable LLVM IR for ARM NEON intrinsics, including aggregate return ABI via `sret`, by-value multi-vector coercion through `[N x i64]`, target intrinsic calls, alias-scope metadata, lane immediates, and exact shuffle masks.

Risks and maintenance notes:

- The checks are very sensitive to LLVM IR spelling and optimization/codegen changes, including temporary bitcasts, metadata numbering, `poison`, `sret` attributes, and shuffle-mask formatting.
- Some expected IR includes bitcast round-trips through `<8 x i8>` / `<16 x i8>` before returning to the semantic element type; backend or CodeGen cleanup could break tests without changing observable intrinsic behavior.
- Lane-store tests encode immediate lane indices and element-size constants, so mistakes there would directly affect generated instruction semantics.
- The `vtrn`/`vuzp`/`vzip` sections heavily depend on exact shuffle masks; these are the main study target when learning how NEON lane rearrangement maps into LLVM IR.
- Alias-scope metadata checks at the end correspond to aggregate result stores for the struct-return intrinsics, so metadata naming and ordering are part of the expected output in this chunk.
