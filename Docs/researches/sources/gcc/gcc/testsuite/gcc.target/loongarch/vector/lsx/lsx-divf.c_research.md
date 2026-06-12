# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-divf.c

## Purpose
This file checks that a simple float division loop does not get rewritten into LSX reciprocal-estimate code when optimization flags explicitly disable unsafe math transforms.

## Important APIs/data structures
The only data structures are three global `float[4]` arrays: `a`, `b`, and `c`. The important test APIs are DejaGnu directives and the compiler flags `-O2 -ffast-math -mrecip -mlsx -mfrecipe -fno-unsafe-math-optimizations`.

## Control flow
`foo` runs a fixed four-iteration loop and computes `c[i] = a[i] / b[i]`. There are no intrinsics in the source; the test relies on the vectorizer and reciprocal optimization passes deciding whether to emit LSX instructions. After compilation, the testsuite scans for `vfdiv.s` and explicitly rejects `vfrecipe.s`.

## Dependencies
This test depends on LSX vectorization being available, on `-mfrecipe` enabling the estimate instruction set, and on the math optimization pipeline honoring `-fno-unsafe-math-optimizations` even when `-ffast-math -mrecip` are also present.

## Integration points
It exercises interaction among loop vectorization, reciprocal transformation logic, and backend instruction selection for LoongArch LSX floating-point division. It is a policy test for optimization gating rather than for explicit intrinsics.

## Risks
The file assumes the loop is vectorized to LSX and that assembly contains a recognizable `vfdiv.s`. If vectorization heuristics change, the test may fail for non-semantic reasons. It also does not verify numeric correctness, only that the conservative transform boundary is preserved.

## Test/build signals
The source is compile-only. A passing build emits `vfdiv.s` and emits no `vfrecipe.s`. A failure indicates either loss of LSX vector division generation or an incorrect reciprocal-estimate rewrite under restricted math semantics.
