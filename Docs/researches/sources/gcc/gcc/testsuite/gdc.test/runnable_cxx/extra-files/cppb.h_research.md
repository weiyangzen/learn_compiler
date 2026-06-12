# Research: sources/gcc/gcc/testsuite/gdc.test/runnable_cxx/extra-files/cppb.h

## Purpose
Declares C++ classes and structs that are intentionally kept in a header so the companion runtime tests can validate constructor, destructor, and virtual-table interoperation across the D/C++ boundary.

## Important APIs/data structures
Named data structures include `Cpp15589Struct`, `Cpp15589Base`, `Cpp15589Derived`, `Cpp15589BaseVirtual`, `Cpp15589DerivedVirtual`, `Cpp15589IntroducingVirtual`, `Base18966`, `A18966`, `B18966`. Primary entry points or helpers defined in the file are `nonVirtual`, `beforeDtor`, `afterDtor`, `beforeIntroducedVirtual`, `afterIntroducedVirtual`.

## Control flow
The file exposes `nonVirtual` as its first concrete entry point and routes the test through a short sequence of setup, callback/descriptor work, and invariant checking.

## Dependencies
Dependencies are intentionally light and come mostly from the standard runtime plus whichever companion test object provides the foreign symbols.

## Integration points
This file is integrated through the GDC runnable C++ interop harness: D-side tests import or link against these C++ symbols and compare the observed calling convention, mangling, and object-model behavior against GCC C++ output.

## Risks
The file targets ABI edge cases such as vector registers, complex scalars, virtual dispatch, or template mangling, all of which are historically prone to backend- and platform-specific regressions.

## Test/build signals
The main signal is successful compilation, linkage with the intended companion test, and execution without symbol, ABI, or contract mismatches.