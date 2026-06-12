# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vect_str_zero.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises AArch64 NEON intrinsics. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `void f(uint32x4_t *p), void g(float32x2_t *p)`.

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

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O1`.
- Post-build validation uses `scan-assembler "stp\txzr, xzr,"`, `scan-assembler "str\txzr, "`, `scan-assembler-not "add\tx\[0-9\]\+, x0, \[0-9\]+"`.
