# Research: sources/gcc/gcc/testsuite/gcc.dg/fold-abs-2.c

## Purpose
Checks a specific tree-folding or canonicalization rule in GCC middle-end dumps, using small functions whose source shape should collapse to a simpler equivalent.

## Important APIs/Data Structures
- Headers: #include <limits.h>
- Macros/data definitions: ABS(x) (x > 0 ? x : -x)
- Top-level functions: f, main

## Control Flow
A small runtime `main` executes hand-picked cases, calling `abort` on any mismatch. Passing execution demonstrates that compile-time folding preserved observable semantics.

## Dependencies
- C headers directly included by the test: #include <limits.h>.

## Integration Points
- Integrates with the runtime branch of the GCC testsuite: the executable must be built and run successfully under DejaGnu.

## Risks
- The main risk is overfitting to a narrow source spelling instead of the broader optimization intent being tested.

## Test/Build Signals
- Mode: /* { dg-do run } */
- Options/feature gates: /* { dg-options "-O1 -fwrapv" } */
