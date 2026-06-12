# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vqdmlsl_high_laneq_s32.c

## Purpose
- Test the vqdmlsl_high_laneq_s32 AArch64 SIMD intrinsic. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `int64x2_t t_vqdmlsl_high_laneq_s32(int64x2_t a, int32x4_t b, int32x4_t c)`.
- Key intrinsics/builtins under test include `vqdmlsl_high_laneq_s32`.

## Control Flow
- Each function is a direct wrapper around one intrinsic expression, keeping the generated assembly easy to match against `dg-final` expectations.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- Assembler scans connect this source to backend instruction selection, peepholes, or absence-of-instruction guarantees.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.
- Lane-oriented tests depend on compile-time constant propagation; unexpected folding changes can move failures between parser, semantic, and backend stages.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-save-temps -O3 -fno-inline`.
- Post-build validation uses `scan-assembler-times "sqdmlsl2\[ \t\]+\[vV\]\[0-9\]+\.2\[dD\], ?\[vV\]\[0-9\]+\.4\[sS\], ?\[vV\]\[0-9\]+\.\[sS\]\\\[0\\\]\n" 1`.
