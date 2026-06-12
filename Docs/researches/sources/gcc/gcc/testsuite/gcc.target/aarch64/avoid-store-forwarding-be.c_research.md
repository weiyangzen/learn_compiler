# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/avoid-store-forwarding-be.c

## Purpose
This file exercises the AArch64 `-favoid-store-forwarding` optimization. Depending on the variant, it checks cases that should trigger the transformation, cases that should not, vector/aggregate corner cases, or big-endian semantic correctness.

## Important APIs/Data Structures
Important local types/functions are local unions and vectors and `ssll`; `__attribute__`; `main`. Several variants use unions to create precise byte-store followed by wider-load patterns. Locally visible functions: `ssll`; `__attribute__`; `main`. Notable builtin/intrinsic calls: `__builtin_abort`.

## Control Flow
Each helper performs one or more narrow stores into a union-backed object and then reads a wider scalar or vector view. Compile-only variants inspect either assembly patterns or the `avoid_store_forwarding` RTL dump; the BE variant executes `main` and checks the reconstructed value directly.

## Dependencies
Dependencies are `-favoid-store-forwarding`, optional RTL dumps, and in one case the `aarch64_big_endian` effective target. No external runtime harness is used beyond `abort` where needed. DejaGnu target filters make the test architecture-sensitive.

## Integration Points
These tests integrate with the dedicated AArch64 store-forwarding avoidance pass and with later lowering of bitfield insertions, load elimination, or vector materialization.

## Risks
The pass is heuristic and interacts with other optimizations, so matching exact dump text or instruction triples is fragile. Several vector cases are already marked as expected failures, which signals known instability.

## Test/Build Signals
Execution mode: `/* { dg-do run } */`. Target/options gates: `/* { dg-require-effective-target aarch64_big_endian } */`; `/* { dg-options "-O2 -favoid-store-forwarding" } */`.
