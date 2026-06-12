# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cond_op_fma_double-1.c

## Purpose
This file is an optimizer idiom-recognition test for conditional operations on x86 vector-capable targets. It is checking that the front end plus middle end preserve patterns that become `.COND_*` internal operations in the optimized dump.

## Important APIs/Data Structures
- Function declarations only: `FMAZ`, `FMA1`, `FMA3`
- Relevant attributes: `noipa,optimize ("O3"`
- Preprocessor surface: `NUM`, `TYPE`, `__BUILTIN_FMA`, `MIN`, `MAX`, `FMA3`, `FMAZ`, `FMA1`
- Key data structures: arrays `a[NUM]`

## Control Flow
Local control flow is minimal or absent. The test primarily relies on declarations, global data, macros, and compiler side effects rather than an explicit in-file execution path.

## Dependencies
- Compiler options: `-O2 -march=skylake-avx512 -fdump-tree-optimized`
- Key macros/config: `NUM`, `TYPE`, `__BUILTIN_FMA`, `MIN`, `MAX`, `FMA3`, `FMAZ`, `FMA1`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-tree-dump-times`, `scan-assembler-times` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.
- Tree-dump expectations are sensitive to internal pass naming and optimizer canonicalization, not just user-visible behavior.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -march=skylake-avx512 -fdump-tree-optimized`
- Final checks: `/* { dg-final { scan-tree-dump-times ".COND_FMA" 3 "optimized" } } */`; `/* { dg-final { scan-tree-dump-times ".COND_FNMA" 3 "optimized" } } */`; `/* { dg-final { scan-tree-dump-times ".COND_FMS" 3 "optimized" } } */`; `/* { dg-final { scan-tree-dump-times ".COND_FNMS" 3 "optimized" } } */`
