# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/bug-1.c

## Purpose
This file is a regression test for a previously broken RVV autovectorization scenario. Its job is to preserve a known-good optimization shape or absence of a bad transform by locking in compile-time signals.

## Important APIs/Data Structures
Macros: N. Named functions/entry points present in this file: main1. Custom data structures: s. Primary scalar types covered: unsigned char, int.

## Control Flow
The file relies on macro expansion through N to stamp out related kernels or harness fragments. It contains 2 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There are 1 explicit conditional branch(es), usually for predicate selection, validation, or guarding expected mismatch cases. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: assert.h. Relevant DejaGnu options: { dg-options "-march=rv64gcv_zvl256b -mabi=lp64d -mrvv-max-lmul=m8 -mrvv-vector-bits=zvl  -fno-vect-cost-model -O3 -fdump-tree-optimized" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-options "-march=rv64gcv_zvl256b -mabi=lp64d -mrvv-max-lmul=m8 -mrvv-vector-bits=zvl  -fno-vect-cost-model -O3 -fdump-tree-optimized" }; { dg-final { scan-tree-dump-times "\.VEC_PERM" 3 "optimized" } }; { dg-final { scan-assembler-not {vmsltu\.vi} } } Key build/test checks: { dg-options "-march=rv64gcv_zvl256b -mabi=lp64d -mrvv-max-lmul=m8 -mrvv-vector-bits=zvl  -fno-vect-cost-model -O3 -fdump-tree-optimized" } | { dg-final { scan-tree-dump-times "\.VEC_PERM" 3 "optimized" } } | { dg-final { scan-assembler-not {vmsltu\.vi} } }
