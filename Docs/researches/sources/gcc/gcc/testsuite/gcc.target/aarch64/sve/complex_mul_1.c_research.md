# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/complex_mul_1.c

## Purpose
Vectorizer-focused test that drives a scalar source pattern through GCC and checks tree-dump or assembler evidence for the intended SVE lowering.

## Important APIs/Data Structures
- Functions under test: foo.

## Control Flow
- Control flow is minimal and mostly linear, because the file exists to isolate a single intrinsic expansion, diagnostic, or optimization case.
- The vectorizer dump is also part of the control path: the test only passes if GCC records the expected transformation in the requested dump file.

## Dependencies
- DejaGnu contract: dg-options "-O2 -fgimple -fdump-tree-optimized".

## Integration Points
- Also integrates with tree-dump validation, tying this file to GCC middle-end vectorizer diagnostics rather than only final assembly.

## Risks
- The main risk surface is GCC backend or ACLE evolution changing lowering details that this targeted regression test assumes.

## Test/Build Signals
- Build flags: `-O2 -fgimple -fdump-tree-optimized`.
