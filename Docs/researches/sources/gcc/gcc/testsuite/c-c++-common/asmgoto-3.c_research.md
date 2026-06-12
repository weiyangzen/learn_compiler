# Research: sources/gcc/gcc/testsuite/c-c++-common/asmgoto-3.c

## Purpose
Exercises GCC front-end and optimizer handling for `asm goto` in `asmgoto-3.c`. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. Inline assembly syntax is the main surface being validated.

## Important APIs and Data Structures
- Functions under test: `foo`.
- Most of the semantic load lives in DejaGnu directives attached to specific lines, so source layout and exact declarations matter.

## Control Flow
Control flow is centered on `asm goto` labels and the optimizer's understanding of them. Any apparent branches exist to keep labels, fallthrough edges, or unreachable paths visible to the compiler.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-Wunused" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/asmgoto-3.c`, so exact source spelling and line placement are part of the contract.

## Risks
- Inline-assembly tests are sensitive to parser details, optimizer rewrites, and backend feature availability.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-Wunused" } */`.
