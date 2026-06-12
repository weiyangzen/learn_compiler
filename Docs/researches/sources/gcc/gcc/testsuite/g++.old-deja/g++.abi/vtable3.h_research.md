# Research: sources/gcc/gcc/testsuite/g++.old-deja/g++.abi/vtable3.h

## Purpose
This file preserves a legacy c++ regression from the older DejaGnu suite. It locks in behavior around ABI, COMDAT/linkage, constructor side effects, or template instantiation so later front-end and linker changes do not reintroduce historical regressions.

## Important APIs/data structures
- Function definitions present: Test, Foo, Baz, A::A, A::~A, B1::B1, and 6 more.
- Declared but externally satisfied interfaces: fprintf, A, ~A, B1, ~B1, B2, and 3 more.
- Important data structures or typedef names: A, Empty.
- Included helper surfaces: <typeinfo>, <stdio.h>.

## Control flow
Executable flow is anchored by Test, Foo, Baz, A::A, A::~A, B1::B1, and 6 more. Visible control constructs include 5 if, 11 return.

## Dependencies
Direct includes: <typeinfo>, <stdio.h>. Runtime/library helpers touched explicitly: fprintf.

## Integration points
- As a header fixture, the file is integrated by inclusion from a sibling `.cc` or `.c` driver rather than standing alone.

## Risks
The main risk is regression drift between the source-level pattern and the exact harness expectation encoded in the directives.

## Test/build signals
Build/test signals: 179 source lines.
