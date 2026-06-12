# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cet-intrin-5.c

## Purpose
This file exercises Intel CET or shadow-stack related x86 code generation. Its purpose is to confirm that GCC emits, suppresses, or wires the expected control-flow protection instructions and metadata for the specific scenario encoded here.

## Important APIs/Data Structures
- Functions defined: `f2`
- Included files: `immintrin.h`

## Control Flow
The file centers on a single function body, `f2`. Its control flow is intentionally simple so the backend or intrinsic expansion being tested is the dominant source of observable behavior.

## Dependencies
- Headers/templates: `immintrin.h`
- Compiler options: `-O2 -mshstk`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-assembler-times` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -mshstk`
- Final checks: `/* { dg-final { scan-assembler-times "saveprevssp" 1 } } */`
