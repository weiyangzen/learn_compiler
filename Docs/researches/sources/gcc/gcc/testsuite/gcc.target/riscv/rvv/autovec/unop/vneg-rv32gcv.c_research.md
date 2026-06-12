# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/vneg-rv32gcv.c

## Purpose
Compile-only code-generation check that scalar negation loops are lowered to RVV integer and floating negation instructions.

## Important APIs/Data Structures
The included template emits seven kernels, and the dg-final checks specifically look for `vrsub.vi` on integer types and `vfneg.v` on floating types.

## Control Flow
Compilation only: DejaGnu builds the shared template under the target march/mabi tuple and then counts expected negation instructions in the assembler output.

## Dependencies
Headers/includes: `vneg-template.h`. Key test options: `-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -ffast-math`.

## Integration Points
These wrappers exist purely to bind the shared template to RV32GCV or RV64GCV plus Zvfh and to encode the expected instruction mix for that target.

## Risks
Instruction-count scans are sensitive to backend canonicalization. A valid implementation that uses a different but equivalent pattern could trip the test even if behavior stays correct.

## Test/Build Signals
Test mode is `compile`. DejaGnu options: `-std=c99 -fno-vect-cost-model -march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=zvl -ffast-math`. Scan/build signals: scan-assembler-times {\tvrsub\.vi} 4; scan-assembler-times {\tvfneg\.v} 3
