# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/pragma-target-2.c

## Purpose
Regression test for GCC RISC-V bug pragma-target-2 that preserves a reduced reproducer and checks the backend or front end behavior expected after the fix.

## Important APIs/Data Structures
Key symbols: __builtin_abort.
Builtins under test: __builtin_abort.

## Control Flow
the code uses explicit abort paths to signal semantic regressions.

## Dependencies
- DejaGnu directives: dg-do compile; dg-options "-march=rv64gc -mabi=lp64d -mtune=rocket -O2".

## Integration Points
- plugs into the standard GCC target testsuite flow: compile this one file with the listed options and evaluate the embedded directives.

## Risks
- the reduced reproducer is intentionally narrow, so unrelated backend heuristic shifts can still affect the expected code shape.

## Test/Build Signals
- mode/options: dg-do compile | dg-options "-march=rv64gc -mabi=lp64d -mtune=rocket -O2"
- validation is compile success under the listed target options
