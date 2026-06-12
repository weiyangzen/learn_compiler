# Research: sources/gcc/gcc/testsuite/gcc.target/visium/bit_test.c

## Purpose
This Visium test checks code generation for bit-test conditions on both word-sized and byte-sized inputs, including low and sign-bit masks. It is validating that the backend uses shift-based extraction where appropriate and emits only the expected number of compares.

## Important APIs/Data Structures
The file defines four small predicates, ``, each of which conditionally calls the external function `bar()`. The masks `4` and `0x80`/`0x80000000` are the important data points because they exercise different bit positions and widths.

## Control Flow
Each helper performs a single `if (value & mask)` test and calls `bar` when the selected bit is set. By covering both `unsigned int` and `unsigned char`, the file probes whether Visium keeps the sequence compact across operand widths.

## Dependencies
There are no library headers; the dependencies are the external `bar`, the Visium backend, `-O2`, and the assembler scans in `/* { dg-do compile } */`, `/* { dg-options "-O2" } */`, `/* { dg-final { scan-assembler-times "lsr" 2 } } */`, `/* { dg-final { scan-assembler-times "cmp" 2 } } */`.

## Integration Points
This test targets front-end truth-value lowering, masking, and branch formation as they are realized by the Visium instruction selector. It is especially relevant for bit operations that can be recognized as shifts plus compares.

## Risks
Instruction counts are sensitive to alternative canonicalizations of bit tests. Equivalent sequences that use different mixes of shift, test, or compare operations would require the scan counts to be updated.

## Test/Build Signals
The file expects exactly two `lsr` mnemonics and two `cmp` mnemonics in the final assembly. The embedded checks are: /* { dg-final { scan-assembler-times "lsr" 2 } } */; /* { dg-final { scan-assembler-times "cmp" 2 } } */.
