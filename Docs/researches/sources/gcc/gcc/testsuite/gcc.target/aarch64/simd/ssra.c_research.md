# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/ssra.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises AArch64 NEON intrinsics. The file is executed as a `compile` testsuite case.
- It narrows code generation to target features requested through `"+nosve"`.

## Important APIs/Data Structures
- Macro scaffolding drives coverage through `SSRA`, `TEST_VDQ_I_MODES`.

## Control Flow
- The main dynamic behavior is loop-based, with 1 explicit `for` loop(s) driving vector or element-wise checks.
- Control flow is largely compile-time: macros expand many near-identical wrappers so the backend sees a broad matrix of operations.

## Dependencies
- It depends on header inputs `stdint.h` for vector types, intrinsics, limits, or runtime helpers.
- Architecture feature selection is part of the contract through `"+nosve"`.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Assembler scans connect this source to backend instruction selection, peepholes, or absence-of-instruction guarantees.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.
- Heavy macro expansion makes failures harder to localize because many generated functions share the same structural template.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O3`.
- Post-build validation uses `scan-assembler "ssra"`, `scan-assembler-not "sshr"`, `scan-assembler-times {ssra\tv[0-9]+\.16b, v[0-9]+\.16b, [0-9]+`, `scan-assembler-times {ssra\tv[0-9]+\.8h, v[0-9]+\.8h, [0-9]+`, plus 2 more final checks.
