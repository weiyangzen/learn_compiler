# Research: sources/gcc/gcc/testsuite/g++.old-deja/g++.pt/instantiate5.cc

## Purpose
This file preserves a legacy c++ regression from the older DejaGnu suite. It locks in behavior around ABI, COMDAT/linkage, constructor side effects, or template instantiation so later front-end and linker changes do not reintroduce historical regressions.

## Important APIs/data structures
- Function definitions present: foo, bar.

## Control flow
Executable flow is anchored by foo, bar. Visible control constructs include 1 return.

## Dependencies
The case is largely self-contained and depends mainly on the testsuite harness, target flags, and the front end/middle end behavior implied by the inline directives.

## Integration points
- The file integrates with the standard GCC testsuite harness through its path placement and any implicit compile/run action derived from the surrounding suite.

## Risks
The main risk is regression drift between the source-level pattern and the exact harness expectation encoded in the directives.

## Test/build signals
Build/test signals: 5 source lines.
