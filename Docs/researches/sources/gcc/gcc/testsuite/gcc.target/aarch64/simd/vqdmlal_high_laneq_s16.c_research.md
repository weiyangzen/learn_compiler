# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vqdmlal_high_laneq_s16.c

## Purpose
- Test the vqdmlal_high_laneq_s16 AArch64 SIMD intrinsic. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `int32x4_t t_vqdmlal_high_laneq_s16(int32x4_t a, int16x8_t b, int16x8_t c)`.
- Key intrinsics/builtins under test include `vqdmlal_high_laneq_s16`.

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
- Post-build validation uses `scan-assembler-times "sqdmlal2\[ \t\]+\[vV\]\[0-9\]+\.4\[sS\], ?\[vV\]\[0-9\]+\.8\[hH\], ?\[vV\]\[0-9\]+\.\[hH\]\\\[0\\\]\n" 1`.
