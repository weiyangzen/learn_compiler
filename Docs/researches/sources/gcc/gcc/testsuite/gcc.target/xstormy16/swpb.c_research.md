# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/swpb.c

## Purpose
Verifies byte-swap recognition on a 16-bit value and expects the dedicated `swpb` instruction.

## Important APIs/Data Structures
Key entry points are `foo`, each encoding a slightly different spelling of the same low-level idiom. The chosen integer types are part of the contract because sign extension, masking, and register width affect whether the backend can use the specialized instruction.

## Control Flow
Each function is a straight-line return expression, which keeps control flow trivial and isolates instruction recognition from broader optimization noise.

## Dependencies
The test depends on the compile-only DejaGNU setup in `/* { dg-options "-O2" } */` and on xstormy16 target patterns for shifts, swaps, or zero-extension.

## Integration Points
These files plug directly into the xstormy16 machine-description combine and peephole rules; they are small enough that any missed optimization is easy to localize to one backend pattern.

## Risks
The scan directives are intentionally brittle: a semantically equivalent but differently spelled instruction sequence can still fail the test. Type promotion changes are another risk because they can block pattern matching.

## Test/Build Signals
Test success comes from compile-only assembly inspection, especially /* { dg-final { scan-assembler "swpb r2" } } */. No runtime harness is present.
