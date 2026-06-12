# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vceq_poly_1.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises vceqq_p64, vceqz_p64, vceqzq_p64. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `uint64x2_t foo(poly64x2_t a, poly64x2_t b), uint64x1_t fooz(poly64x1_t a), uint64x2_t fooqz(poly64x2_t a)`.
- Key intrinsics/builtins under test include `vceqq_p64`, `vceqz_p64`, `vceqzq_p64`.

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
- Build flags encoded in the test are `-O`.
- Post-build validation uses `scan-assembler-times "cmeq\\tv\[0-9\]+\.2d, v\[0-9\]+\.2d, v\[0-9\]+\.2d" 1`, `scan-assembler-times "cmeq\\td\[0-9\]+, d\[0-9\]+, #0" 1`, `scan-assembler-times "cmeq\\tv\[0-9\]+\.2d, v\[0-9\]+\.2d, #0" 1`.
