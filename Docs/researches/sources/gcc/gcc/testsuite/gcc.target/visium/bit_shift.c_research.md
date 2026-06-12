# Research: sources/gcc/gcc/testsuite/gcc.target/visium/bit_shift.c

## Purpose
This Visium compile-only test checks that a shifting bit-count loop does not need an extra compare instruction in the generated assembly. It is effectively a compare-elimination quality check for loop control on this target.

## Important APIs/Data Structures
The file defines `bit_shift(long int x)` and uses only plain integer locals `i` and `n`. There are no external helper APIs; the evidence comes from the final assembler scan.

## Control Flow
The function loops while the input word is nonzero and the bit index stays within the machine word width, accumulating the low bit and shifting right each iteration. That compact loop shape makes redundant compare generation easy to detect.

## Dependencies
Dependencies are limited to the Visium backend, `-O`, and the DejaGnu directives `/* { dg-do compile } */`, `/* { dg-options "-O" } */`, `/* { dg-final { scan-assembler-not "cmp" { xfail *-*-* } } } */`.

## Integration Points
The test links generic loop lowering and compare elimination to Visium branch generation. It protects the target from regressing back to explicit compare-heavy loops.

## Risks
The comment already marks the assembly scan as `xfail`, which documents known instability in whether a `cmp` remains. Small optimizer ordering changes can flip the result without changing semantics.

## Test/Build Signals
Success is measured only by the `scan-assembler-not` rule on `cmp`, currently guarded with `xfail`. The file directives are: /* { dg-final { scan-assembler-not "cmp" { xfail *-*-* } } } */.
