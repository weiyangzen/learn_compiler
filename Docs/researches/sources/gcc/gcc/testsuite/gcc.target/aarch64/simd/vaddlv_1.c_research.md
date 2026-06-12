# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vaddlv_1.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises AArch64 NEON intrinsics. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Macro scaffolding drives coverage through `FUNC`, `FUNCQ`.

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
- Post-build validation uses `scan-assembler-times {saddlv\th[0-9]+, v0\.8b`, `scan-assembler-times {saddlv\ts[0-9]+, v0\.4h`, `scan-assembler-times {saddlp\tv[0-9]+\.1d, v0\.2s`, `scan-assembler-times {uaddlv\th[0-9]+, v0\.8b`, plus 8 more final checks.
