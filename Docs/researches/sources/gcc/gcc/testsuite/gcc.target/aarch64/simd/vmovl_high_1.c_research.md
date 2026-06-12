# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vmovl_high_1.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises AArch64 NEON intrinsics. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Macro scaffolding drives coverage through `FUNC`.

## Control Flow
- Control flow is largely compile-time: macros expand many near-identical wrappers so the backend sees a broad matrix of operations.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- Assembler scans connect this source to backend instruction selection, peepholes, or absence-of-instruction guarantees.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.
- Heavy macro expansion makes failures harder to localize because many generated functions share the same structural template.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O2`.
- Post-build validation uses `scan-assembler-times {sxtl2\tv0\.8h, v0\.16b`, `scan-assembler-times {sxtl2\tv0\.4s, v0\.8h`, `scan-assembler-times {sxtl2\tv0\.2d, v0\.4s`, `scan-assembler-times {uxtl2\tv0\.8h, v0\.16b`, plus 2 more final checks.
