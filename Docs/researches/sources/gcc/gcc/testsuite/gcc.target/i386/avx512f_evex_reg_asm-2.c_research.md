# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f_evex_reg_asm-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f_evex_reg_asm-2.c` is a small compile-only x86 regression case whose helper functions act as stable anchors for instruction-selection or optimization checks in the GCC testsuite.

## Important APIs/data structures
Defined functions: foo.

## Control flow
The file exposes 1 helper function(s) and keeps control flow intentionally shallow so backend instruction selection stays easy to inspect.

## Dependencies
Required compiler options: -O2 -mavx512f -ffixed-xmm0 -ffixed-xmm1 -ffixed-xmm2 -ffixed-xmm3 -ffixed-xmm4 -ffixed-xmm5 -ffixed-xmm6 -ffixed-xmm7 -ffixed-xmm8 -ffixed-xmm9 -ffixed-xmm10 -ffixed-xmm11 -ffixed-xmm12 -ffixed-xmm13 -ffixed-xmm14 -ffixed-xmm15.

## Integration points
The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Use of `volatile` intentionally suppresses some optimizations; backend changes that alter how volatility interacts with intrinsic expansion can shift the generated code shape.

## Test/build signals
Execution mode: /* { dg-do compile { target { ! ia32 } } } */. Build flags: -O2 -mavx512f -ffixed-xmm0 -ffixed-xmm1 -ffixed-xmm2 -ffixed-xmm3 -ffixed-xmm4 -ffixed-xmm5 -ffixed-xmm6 -ffixed-xmm7 -ffixed-xmm8 -ffixed-xmm9 -ffixed-xmm10 -ffixed-xmm11 -ffixed-xmm12 -ffixed-xmm13 -ffixed-xmm14 -ffixed-xmm15. Assembler checks present: 2.
