# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/bug-5.c

## Purpose
This file is a regression test for a previously broken RVV autovectorization scenario. Its job is to preserve a known-good optimization shape or absence of a bad transform by locking in compile-time signals.

## Important APIs/Data Structures
Named functions/entry points present in this file: check, bug, main. Primary scalar types covered: unsigned char, int.

## Control Flow
It contains 1 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There are 1 explicit conditional branch(es), usually for predicate selection, validation, or guarding expected mismatch cases. A `main` function drives the test by preparing buffers, invoking the generated routines, and aborting or asserting on the first semantic mismatch.

## Dependencies
Relevant DejaGnu options: { dg-options "-march=rv64gc_zve32f -mabi=lp64d -O2 -mrvv-max-lmul=m4 -mrvv-vector-bits=zvl" }

## Integration Points
It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The file is highly macro-driven, which broadens type coverage but can make a failure report less local than the underlying code-generation issue.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-options "-march=rv64gc_zve32f -mabi=lp64d -O2 -mrvv-max-lmul=m4 -mrvv-vector-bits=zvl" } No explicit scan directives are present beyond the basic harness directives, so success is signaled by clean compilation or a passing runtime exit status.
