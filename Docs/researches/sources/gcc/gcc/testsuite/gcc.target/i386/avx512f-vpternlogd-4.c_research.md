# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vpternlogd-4.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512f-vpternlogd-4.c` enumerates boolean vector expressions over three operands so GCC can fold them into `vpternlogd`/`vpternlogq`-shaped logic instead of emitting longer instruction sequences.

## Important APIs/data structures
Defined functions: foo_0_1, foo_1_1, foo_2_1, foo_3_1, foo_4_1, foo_5_1, foo_6_1, foo_7_1, foo_8_1, foo_8_2, and 683 more. The core data structure is a 128-bit vector typedef whose lane-wise bitwise operators let the optimizer match ternary truth-table patterns.

## Control flow
There is no runtime path. The file is a flat catalogue of tiny functions, each returning one boolean expression variant over `a`, `b`, and `c`; GCC optimization is expected to canonicalize these formulas into ternary-logic instructions during compilation.

## Dependencies
Required compiler options: -O2 -mavx512f.

## Integration points
The final integration step is with DejaGnu dg-final scanning, which inspects the produced assembler for exact mnemonics, masking decorators, or forbidden fallback sequences.

## Risks
Assembler-regex tests are brittle: harmless mnemonic spelling changes, register-allocation differences, or alternative but equivalent instruction sequences can trigger failures.

## Test/build signals
Execution mode: /* { dg-do compile } */. Build flags: -O2 -mavx512f. Assembler checks present: 2.
