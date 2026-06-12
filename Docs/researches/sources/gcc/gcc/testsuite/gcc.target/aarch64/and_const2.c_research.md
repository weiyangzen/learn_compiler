# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/and_const2.c

## Purpose
This compile-only test checks logical-immediate recognition for `64-bit` `and` masks. It verifies that two successive constant masks are emitted as direct `and` instructions without needing `movk` materialization.

## Important APIs/Data Structures
The file is minimal: a single `f2` function applies two constant `&=` operations and returns the result. The only important API is the builtin C `&` operator and GCC's AArch64 logical-immediate matcher. Locally visible functions: `f2`.

## Control Flow
Control flow is linear with no branches. The test passes if compilation emits exactly two `and` instructions and no `movk`, which proves both constants were recognized as encodable immediates.

## Dependencies
There are no source-level dependencies beyond standard C syntax. The real dependency is the AArch64 backend's immediate encoding logic under `-O2`.

## Integration Points
This integrates with combine/expand-time constant lowering for scalar logical operations. It is a narrow regression test for code quality, not semantic correctness.

## Risks
The test is brittle to optimization restructuring that could fold the two masks together or materialize them differently while remaining correct. It also assumes the same immediate-encoding policy across tuning changes.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O2" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "and\t" 2 } } */`; `/* { dg-final { scan-assembler-not "movk\t" } } */`.
