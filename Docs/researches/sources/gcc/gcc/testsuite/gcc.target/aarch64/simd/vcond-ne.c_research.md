# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vcond-ne.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises AArch64 NEON intrinsics. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `void foo()`.

## Control Flow
- The main dynamic behavior is loop-based, with 1 explicit `for` loop(s) driving vector or element-wise checks.
- Each function is a direct wrapper around one intrinsic expression, keeping the generated assembly easy to match against `dg-final` expectations.

## Dependencies
- Testsuite gating relies on effective-target checks: `vect_int, vect_float, vect_condition`.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Assembler scans connect this source to backend instruction selection, peepholes, or absence-of-instruction guarantees.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Feature gating is declared with `vect_int, vect_float, vect_condition`.
- Post-build validation uses `scan-assembler-not "\[ \t\]not\[ \t\]"`.
