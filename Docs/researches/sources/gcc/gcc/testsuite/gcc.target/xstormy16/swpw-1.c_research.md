# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/swpw-1.c

## Purpose
Checks whether swapping two call arguments is lowered with the dedicated `swpw` register exchange.

## Important APIs/Data Structures
Key entry points are `foo`, each encoding a slightly different spelling of the same low-level idiom. `ext` is an external sink used only to force argument materialization, making the register permutation observable.

## Control Flow
Each helper computes a value or swaps call arguments and immediately forwards the result to `ext`, so the entire observable behavior is encoded in the generated call sequence.

## Dependencies
The test depends on the compile-only DejaGNU setup in `/* { dg-options "-O2" } */` and on xstormy16 target patterns for shifts, swaps, or zero-extension.

## Integration Points
These files plug directly into the xstormy16 machine-description combine and peephole rules; they are small enough that any missed optimization is easy to localize to one backend pattern.

## Risks
The scan directives are intentionally brittle: a semantically equivalent but differently spelled instruction sequence can still fail the test. Type promotion changes are another risk because they can block pattern matching.

## Test/Build Signals
Test success comes from compile-only assembly inspection, especially /* { dg-final { scan-assembler "swpw r3,r2" } } */. No runtime harness is present.
