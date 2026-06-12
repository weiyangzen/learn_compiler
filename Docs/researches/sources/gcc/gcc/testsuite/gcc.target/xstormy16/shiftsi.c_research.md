# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/shiftsi.c

## Purpose
Checks that 32-bit left and right shifts on xstormy16 compile without redundant move or OR instructions.

## Important APIs/Data Structures
Key entry points are `ashift_1`, `ashift_2`, `lshiftrt_1`, `lshiftrt_2`, `ashiftrt_1`, `ashiftrt_2`, each encoding a slightly different spelling of the same low-level idiom.

## Control Flow
Each function is a straight-line return expression, which keeps control flow trivial and isolates instruction recognition from broader optimization noise.

## Dependencies
The test depends on the compile-only DejaGNU setup in `/* { dg-options "-O2" } */` and on xstormy16 target patterns for shifts, swaps, or zero-extension.

## Integration Points
These files plug directly into the xstormy16 machine-description combine and peephole rules; they are small enough that any missed optimization is easy to localize to one backend pattern.

## Risks
The scan directives are intentionally brittle: a semantically equivalent but differently spelled instruction sequence can still fail the test. Type promotion changes are another risk because they can block pattern matching.

## Test/Build Signals
Test success comes from compile-only assembly inspection, especially /* { dg-final { scan-assembler-not "mov " } } */; /* { dg-final { scan-assembler-not "or " } } */. No runtime harness is present.
