# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/dyn-lmul-conv-2.c

## Purpose
Compile-only RVV test that verifies dynamic LMUL selection for widening or narrowing integer conversions by counting the LMUL classes emitted in assembly.

## Important APIs/Data Structures
- Functions defined here: void foo2x1 (unsigned char *restrict a, unsigned short *restrict b, int n); void foo2x2 (unsigned short *restrict a, unsigned int *restrict b, int n); void foo2x3 (unsigned int *restrict a, unsigned long *restrict b, int n); void foo4x1 (unsigned char *restrict a, unsigned int *restrict b, int n); void foo4x2 (unsigned short *restrict a, unsigned long *restrict b, int n); void foo8x (unsigned char *restrict a, unsigned long *restrict b, int n)

## Control Flow
- The core execution path is dominated by 6 `for` loop(s), which is what GCC’s RVV vectorizer is expected to recognize.

## Dependencies
- DejaGnu directives define the execution mode and target contract: dg-do compile ; dg-options "-O3 -march=rv64gcv -mabi=lp64d -mrvv-max-lmul=conv-dynamic" 
- Target-specific compiler options bake in RVV feature expectations via: -O3 -march=rv64gcv -mabi=lp64d -mrvv-max-lmul=conv-dynamic

## Integration Points
- Its observable contract reaches the backend assembler output, so integration spans the vectorizer, RTL expansion, and final RVV instruction selection.
- The emitted LMUL mix is the integration signal: this file is coupled to the RVV cost model and mode-selection logic rather than a single instruction mnemonic.

## Risks
- Assembly-string checks are brittle: harmless instruction scheduling or naming changes can break the test even when semantics remain correct.

## Test/Build Signals
- Harness mode and options: dg-do compile ; dg-options "-O3 -march=rv64gcv -mabi=lp64d -mrvv-max-lmul=conv-dynamic" 
- Post-pass checks: scan-assembler-times ",m1," 7; scan-assembler-times ",m2," 3; scan-assembler-times ",m4," 1; scan-assembler-times ",m8," 1; scan-assembler-not ",mf2,"
