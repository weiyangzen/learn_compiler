# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/ands_2.c

## Purpose
This file checks that bit-test patterns are compiled with `ands` so the result value and condition flags are produced in one instruction. Depending on the variant, it also verifies runtime behavior of the surrounding C logic.

## Important APIs/Data Structures
`ands_si_test1`; `ands_si_test2`; `ands_si_test3`; `ands_di_test1`; `ands_di_test2`; `ands_di_test3`; `main` Locally visible functions: `ands_si_test1`; `ands_si_test2`; `ands_si_test3`; `ands_di_test1`; `ands_di_test2`; `ands_di_test3`; `main`. Important local types: `typedef long long s64;`.

## Control Flow
The helper functions compute an `&` expression, branch on the result or on a relational test, and return either the masked value or an alternate expression. Run variants execute those helpers from `main` and call `abort` if any semantic check fails; compile-only variants rely purely on the assembler scan.

## Dependencies
Dependencies are `abort` for run tests and the `scan-assembler` directives that demand specific `ands` forms, including immediate and shifted-register encodings. The tests are tuned with `-O2` and often disable inlining to keep the target pattern visible.

## Integration Points
The integration point is the AArch64 condition-code optimization path that chooses `ands` instead of a separate `and` followed by compare/test. These files also check width selection for both W and X registers.

## Risks
Small control-flow changes in the optimizer can suppress the exact `ands` form while preserving semantics, so the instruction expectations are intentionally strict. Run variants also mix semantic regressions with codegen regressions, which can complicate debugging.

## Test/Build Signals
Execution mode: `/* { dg-do run } */`. Target/options gates: `/* { dg-options "-O2 --save-temps -fno-inline" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler "ands\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+" } } */`; `/* { dg-final { scan-assembler "ands\tw\[0-9\]+, w\[0-9\]+, -1717986919" } } */`; `/* { dg-final { scan-assembler "ands\tw\[0-9\]+, w\[0-9\]+, w\[0-9\]+, lsl 3" } } */`; `/* { dg-final { scan-assembler "ands\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+" } } */`; `/* { dg-final { scan-assembler "ands\tx\[0-9\]+, x\[0-9\]+, -6148914691236517206" } } */`; `/* { dg-final { scan-assembler "ands\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+, lsl 3" } } */`.
