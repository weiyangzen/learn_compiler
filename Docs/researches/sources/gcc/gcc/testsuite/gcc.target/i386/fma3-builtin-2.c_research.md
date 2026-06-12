# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma3-builtin-2.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses compile-time checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- Functions defined: `vector_fma`, `vector_fms`, `vector_fnma`, `vector_fnms`, `vector_fmaf`, `vector_fmsf`, `vector_fnmaf`, `vector_fnmsf`
- Builtins/intrinsics touched: `__builtin_fma`, `__builtin_fmaf`
- Relevant attributes: `__aligned__(32`
- Preprocessor surface: `SIZE`
- Key data structures: arrays `vda[SIZE]`, `vdb[SIZE]`, `vdc[SIZE]`, `vdd[SIZE]`, `vfa[SIZE]`, `vfb[SIZE]`, `vfc[SIZE]`, `vfd[SIZE]`

## Control Flow
The translation unit defines multiple small helpers `vector_fma`, `vector_fms`, `vector_fnma`, `vector_fnms`, `vector_fmaf`, `vector_fmsf`, `vector_fnmaf`, `vector_fnmsf`. Their flow is typically straight-line arithmetic, compare/select logic, loop-based array processing, or thin wrappers around builtins so generated code stays easy for the testsuite to inspect.

## Dependencies
- Compiler options: `-O3 -mfma -mno-fma4 -mtune=generic`
- Key macros/config: `SIZE`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.
- It exercises x86-specific interfaces such as `__builtin_fma`, `__builtin_fmaf`, coupling the test to backend builtin or intrinsic support.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O3 -mfma -mno-fma4 -mtune=generic`
- Final checks: `/* { dg-final { scan-assembler-times "vfmadd...ps" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmadd...pd" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmsub...ps" 1 } } */`; `/* { dg-final { scan-assembler-times "vfmsub...pd" 1 } } */`
