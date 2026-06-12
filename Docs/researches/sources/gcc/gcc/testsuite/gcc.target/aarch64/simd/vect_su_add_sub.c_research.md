# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vect_su_add_sub.c

## Purpose
- Ensure we use the signed/unsigned extend vectorized add and sub The file is executed as a `compile` testsuite case.
- It narrows code generation to target features requested through `"+nosve"`.

## Important APIs/Data Structures
- Top-level test entry points are `void add(), void subtract(), void uadd(), void usubtract()`.
- Macro scaffolding drives coverage through `N`.

## Control Flow
- The main dynamic behavior is loop-based, with 4 explicit `for` loop(s) driving vector or element-wise checks.
- Control flow is largely compile-time: macros expand many near-identical wrappers so the backend sees a broad matrix of operations.

## Dependencies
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
- Post-build validation uses `scan-assembler-times "\[ \t\]saddw2\[ \t\]+" 1`, `scan-assembler-times "\[ \t\]saddw\[ \t\]+" 1`, `scan-assembler-times "\[ \t\]ssubw2\[ \t\]+" 1`, `scan-assembler-times "\[ \t\]ssubw\[ \t\]+" 1`, plus 4 more final checks.
