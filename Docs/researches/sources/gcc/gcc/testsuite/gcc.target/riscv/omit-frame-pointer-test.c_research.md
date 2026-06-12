# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/omit-frame-pointer-test.c

## Purpose
Validates RISC-V frame-pointer omission or preservation policy by compiling shared helper code under a specific option mix and scanning the generated prologue/epilogue assembly.

## Important APIs/Data Structures
Key symbols: inc, bar.

## Control Flow
primary entry points in this file are inc, bar.

## Dependencies
- No extra includes or helper declarations beyond what is embedded in the file; the main dependency is the GCC testsuite DejaGnu harness.

## Integration Points
- plugs into the standard GCC target testsuite flow: compile this one file with the listed options and evaluate the embedded directives.

## Risks
- the reduced reproducer is intentionally narrow, so unrelated backend heuristic shifts can still affect the expected code shape.

## Test/Build Signals
- validation is compile success under the listed target options
