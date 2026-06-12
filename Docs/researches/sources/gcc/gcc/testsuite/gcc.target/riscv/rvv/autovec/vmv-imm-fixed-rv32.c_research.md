# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vmv-imm-fixed-rv32.c

## Purpose
This compile-only wrapper instantiates the `vmv-imm` broadcast templates under a specific RV32/RV64 and fixed/scalable vector-bits configuration, then checks the mix of `vmv.v.i` and `vmv.v.x` instructions.

## Important APIs/Data Structures
Important APIs are the macro expansions or included bodies rooted in no direct macro invocations; behavior comes from an included test body. Within this file, the visible type matrix is type coverage is inherited from included sources or local helper definitions; the visible lane-count matrix is no explicit lane-count matrix in this file. These declarations are intentionally repetitive so the tests can cover many fixed-length RVV modes with minimal handwritten code.

## Control Flow
The compilation-only wrapper includes the template so all constant-fill helpers are instantiated under a particular ISA and vector-bits mode. Control flow lives in the included template functions; this wrapper only sets the test configuration and assembly expectations.

## Dependencies
Local includes: `vmv-imm-template.h` Primary test options: `-std=c99 -march=rv32gcv -mabi=ilp32d -fno-vect-cost-model -mrvv-vector-bits=zvl -fno-builtin`

## Integration Points
This file integrates with `vmv-imm-template.h`, which supplies the actual fill helpers. The compile-only wrappers feed assembler pattern checks, while `vmv-imm-run.c` provides end-to-end semantic validation of the same generated functions.

## Risks
Main risks are backend instruction-selection regressions, cost-model changes that alter whether vectorization is considered profitable, and fragile assembler-count expectations when surrounding optimization pipelines change. The template-based broadcast tests additionally depend on immediate-range handling, so regressions can show up as a silent shift from `vmv.v.i` to `vmv.v.x` or vice versa even when runtime semantics stay correct.

## Test/Build Signals
Test mode is `compile`. expects `vmv.v.i` exactly 32 time(s); expects `vmv.v.x` exactly 8 time(s).
