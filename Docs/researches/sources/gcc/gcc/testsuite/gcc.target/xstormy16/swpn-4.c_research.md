# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/swpn-4.c

## Purpose
Verifies wider expressions that preserve the upper byte still recognize the lower-byte nibble swap pattern.

## Important APIs/Data Structures
Key entry points are `ior_abc`, `ior_acb`, `ior_bac`, `ior_bca`, `ior_cab`, `ior_cba`, `xor_abc`, `xor_acb`, each encoding a slightly different spelling of the same low-level idiom.

## Control Flow
Each function is a straight-line return expression, which keeps control flow trivial and isolates instruction recognition from broader optimization noise.

## Dependencies
The test depends on the compile-only DejaGNU setup in `/* { dg-options "-O2" } */` and on xstormy16 target patterns for shifts, swaps, or zero-extension.

## Integration Points
These files plug directly into the xstormy16 machine-description combine and peephole rules; they are small enough that any missed optimization is easy to localize to one backend pattern.

## Risks
The scan directives are intentionally brittle: a semantically equivalent but differently spelled instruction sequence can still fail the test. Type promotion changes are another risk because they can block pattern matching.

## Test/Build Signals
Test success comes from compile-only assembly inspection, especially /* { dg-final { scan-assembler-times "swpn r2" 18 } } */. No runtime harness is present.
