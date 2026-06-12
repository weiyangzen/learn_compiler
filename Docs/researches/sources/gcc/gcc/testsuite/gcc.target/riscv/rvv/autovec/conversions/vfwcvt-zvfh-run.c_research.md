# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/conversions/vfwcvt-zvfh-run.c

## Purpose
Runtime RVV conversion harness that drives conversion kernels across multiple sizes and values, then validates each element against the scalar C cast or extension semantics.

## Important APIs/Data Structures
- Functions defined here: RUN (_Float16, float) \ RUN (_Float16, double) int main ()
- Macro layer drives most coverage: SZ, EPS, RUN, RUN_ALL
- Listed-source includes tie this file to sibling test assets: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/conversions/vfwcvt-template.h
- External dependencies referenced by include: assert.h
- `assert` is used as the runtime oracle for elementwise conversion results.

## Control Flow
- The core execution path is dominated by 2 `for` loop(s), which is what GCC’s RVV vectorizer is expected to recognize.
- Runtime harnesses follow a two-phase flow: initialize deterministic inputs, call the kernel, then validate every result against scalar semantics.

## Dependencies
- DejaGnu directives define the execution mode and target contract: dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=scalable" 

## Integration Points
- This source integrates with sibling test assets by textual inclusion: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/conversions/vfwcvt-template.h
- The runtime entry point is `main`, which lets the DejaGnu harness validate semantic correctness on a RISC-V vector-capable target instead of only matching text in dumps.
- Half-precision coverage links this file to the RVV `zvfh` feature subset and to frontend support for `_Float16`.

## Risks
- Runtime coverage is deterministic but narrow; the chosen sizes and values validate representative behavior, not exhaustive corner cases such as NaNs, signed zero, or overflow edges unless explicitly encoded.

## Test/Build Signals
- Harness mode and options: dg-additional-options "-std=c99 -fno-vect-cost-model -mrvv-vector-bits=scalable" 
- Local test constants shape coverage: SZ=512; EPS=1e-4
- Failure signal is `assert`, which makes the run tests depend on exact or epsilon-bounded equality as encoded in the source.
