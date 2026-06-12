# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma_double_5.c

## Purpose
This file is part of the i386 FMA/FMA4 regression suite. It uses compile-time checks to verify that fused multiply-add style intrinsics, scalar expressions, or shared test data map to the expected x86 behavior.

## Important APIs/Data Structures
- No local function bodies are defined in this file; it works through data declarations, macros, or included templates.
- Preprocessor surface: `TYPE`
- Included files: `fma_5.h`

## Control Flow
Local control flow is minimal or absent. The test primarily relies on declarations, global data, macros, and compiler side effects rather than an explicit in-file execution path.

## Dependencies
- Headers/templates: `fma_5.h`
- Compiler options: `-O2 -Wno-attributes -mfpmath=sse -mfma`
- Key macros/config: `TYPE`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -Wno-attributes -mfpmath=sse -mfma`
- Final checks: `/* { dg-final { scan-assembler-times "vfmadd\[132\]+sd" 12  } } */`; `/* { dg-final { scan-assembler-times "vfmsub\[132\]+sd" 12  } } */`; `/* { dg-final { scan-assembler-times "vfnmadd\[132\]+sd" 4  } } */`; `/* { dg-final { scan-assembler-times "vfnmsub\[132\]+sd" 4  } } */`
