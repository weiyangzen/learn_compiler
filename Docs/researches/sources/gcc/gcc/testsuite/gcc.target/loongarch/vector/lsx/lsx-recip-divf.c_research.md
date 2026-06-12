# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-recip-divf.c

## Purpose
This file checks that a vectorizable float-division loop is rewritten to use the LSX reciprocal-estimate instruction when reciprocal optimizations are enabled.

## Important APIs/data structures
The data model is three global `float[4]` arrays: `a`, `b`, and `c`. The controlling APIs are compiler options `-O2 -ffast-math -mrecip -mlsx -mfrecipe` and a final `scan-assembler "vfrecipe.s"` directive.

## Control flow
`foo` loops over four elements and computes `c[i] = a[i] / b[i]`. The source itself is scalar C, but the test expects the optimizer and vectorizer to recognize the pattern and lower it into LSX reciprocal-estimate based code.

## Dependencies
It depends on fast-math allowing approximate reciprocal transforms, `-mrecip` enabling the optimization policy, `-mfrecipe` enabling the estimate instruction family, and LSX vectorization being selected for the loop.

## Integration points
This is a cross-pass integration test: scalar loop analysis, vectorization, math transform legality, and LoongArch instruction selection all have to align to produce `vfrecipe.s`.

## Risks
The test is intentionally permissive and only requires presence of `vfrecipe.s`, not absence of refinement steps or exact opcode counts. That means it can miss quality regressions or extra unwanted instructions as long as the estimate instruction still appears somewhere.

## Test/build signals
The file passes if compilation succeeds and the final assembly contains `vfrecipe.s`. A failure indicates that reciprocal-based LSX lowering stopped firing for this canonical division loop.
