# Research: sources/gcc/gcc/testsuite/g++.old-deja/g++.other/comdat3-aux.cc

## Purpose
This file preserves a legacy c++ regression from the older DejaGnu suite. It locks in behavior around ABI, COMDAT/linkage, constructor side effects, or template instantiation so later front-end and linker changes do not reintroduce historical regressions.

## Important APIs/data structures
- Function definitions present: f.
- Included helper surfaces: "comdat3.h".

## Control flow
Executable flow is anchored by f. Because the file is only a wrapper include, its control flow is delegated entirely to the included helper.

## Dependencies
Direct includes: "comdat3.h". Local testsuite coupling comes from "comdat3.h", which usually points at sibling helper headers or target support shims.

## Integration points
- Its filename marks it as one half of a multi-file regression where another translation unit provides the complementary definitions or the test entry point.

## Risks
The main risk is regression drift between the source-level pattern and the exact harness expectation encoded in the directives.

## Test/build signals
Build/test signals: 6 source lines.
