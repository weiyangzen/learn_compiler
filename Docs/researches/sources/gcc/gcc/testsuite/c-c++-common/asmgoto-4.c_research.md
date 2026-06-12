# Research: sources/gcc/gcc/testsuite/c-c++-common/asmgoto-4.c

## Purpose
PR middle-end/44071. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_unreachable`.

## Important APIs and Data Structures
- Functions under test: `f1`, `b1`, `f2`, `b2`.
- Builtin entry points: `__builtin_unreachable`.

## Control Flow
Control flow is centered on `asm goto` labels and the optimizer's understanding of them. Any apparent branches exist to keep labels, fallthrough edges, or unreachable paths visible to the compiler.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-O2" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asmgoto-4.c`, so exact source spelling and line placement are part of the contract.

## Risks
- Inline-assembly tests are sensitive to parser details, optimizer rewrites, and backend feature availability.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-O2" } */`.
