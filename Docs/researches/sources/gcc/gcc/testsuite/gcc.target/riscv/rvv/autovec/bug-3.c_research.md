# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/bug-3.c

## Purpose
This file is a regression test for a previously broken RVV autovectorization scenario. Its job is to preserve a known-good optimization shape or absence of a bad transform by locking in compile-time signals.

## Important APIs/Data Structures
Macros: N. Named functions/entry points present in this file: foo. Primary scalar types covered: float, int.

## Control Flow
The file relies on macro expansion through N to stamp out related kernels or harness fragments. It contains 1 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Relevant DejaGnu options: { dg-options "-march=rv64gcv_zvl512b -mabi=lp64d -mrvv-max-lmul=m8 -mrvv-vector-bits=scalable -fno-vect-cost-model -O2 -ffast-math -fno-schedule-insns -fno-schedule-insns2" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. Floating-point coverage is intentionally exercised under `-ffast-math`, which is useful for vectorization but weaker than strict IEEE validation.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-options "-march=rv64gcv_zvl512b -mabi=lp64d -mrvv-max-lmul=m8 -mrvv-vector-bits=scalable -fno-vect-cost-model -O2 -ffast-math -fno-schedule-insns -fno-schedule-insns2" }; { dg-final { check-function-bodies "**" "" } }; { dg-final { scan-assembler-not {li\s+[a-x0-9]+,\s*0} } } Key build/test checks: { dg-final { scan-assembler-not {li\s+[a-x0-9]+,\s*0} } }
