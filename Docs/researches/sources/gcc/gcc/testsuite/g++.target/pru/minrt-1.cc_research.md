# Research: sources/gcc/gcc/testsuite/g++.target/pru/minrt-1.cc

## Purpose
This file is a pru target regression in GCC's testsuite and exists to freeze the behavior exercised by `minrt-1`.

## Important APIs/data structures
- Function definitions present: main.

## Control flow
Executable flow is anchored by main. Visible control constructs include 1 for.

## Dependencies
The case is largely self-contained and depends mainly on the testsuite harness, target flags, and the front end/middle end behavior implied by the inline directives.

## Integration points
- Primary harness options: -O1 -minrt.

## Risks
The test is target- and codegen-sensitive, so backend lowering changes, register allocation differences, or ABI retuning can change the expected dump shape.

## Test/build signals
Build/test signals: 10 source lines, 1 dg-options markers.
