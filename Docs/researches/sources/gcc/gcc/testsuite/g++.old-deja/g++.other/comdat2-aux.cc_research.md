# Research: sources/gcc/gcc/testsuite/g++.old-deja/g++.other/comdat2-aux.cc

## Purpose
This file preserves a legacy c++ regression from the older DejaGnu suite. It locks in behavior around ABI, COMDAT/linkage, constructor side effects, or template instantiation so later front-end and linker changes do not reintroduce historical regressions.

## Important APIs/data structures
- Function definitions present: f, S, ~S, g.
- Declared but externally satisfied interfaces: a::f.
- Important data structures or typedef names: S.

## Control flow
Executable flow is anchored by f, S, ~S, g. Visible control constructs include 2 return.

## Dependencies
The case is largely self-contained and depends mainly on the testsuite harness, target flags, and the front end/middle end behavior implied by the inline directives.

## Integration points
- Its filename marks it as one half of a multi-file regression where another translation unit provides the complementary definitions or the test entry point.

## Risks
The main risk is regression drift between the source-level pattern and the exact harness expectation encoded in the directives.

## Test/build signals
Build/test signals: 17 source lines.
