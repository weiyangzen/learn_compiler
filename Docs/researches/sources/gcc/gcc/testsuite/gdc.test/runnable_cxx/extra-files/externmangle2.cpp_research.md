# Research: sources/gcc/gcc/testsuite/gdc.test/runnable_cxx/extra-files/externmangle2.cpp

## Purpose
Extends the mangling coverage to template-template parameters, function-reference template arguments, static data references, namespace-qualified types, and const global objects.

## Important APIs/data structures
Named data structures include `Test32NS1`, `Foo`, `Bar`, `Test32NS2`, `Test32`, `Test33`, `Test34`, `Test34A`, `Test37`, `Test37A`. Primary entry points or helpers defined in the file are `test32a`, `test32b`, `test32c`, `test32d`, `test33a`, `test33`, `Test34A::foo`, `test34`, `test37`, `test38`.

## Control flow
The file exposes `test32a` as its first concrete entry point and routes the test through a short sequence of setup, callback/descriptor work, and invariant checking.

## Dependencies
External linkage points include `extern XXX const * const  test41 = 0`, `extern XXX const * const  test42 = 0`.

## Integration points
This file is integrated through the GDC runnable C++ interop harness: D-side tests import or link against these C++ symbols and compare the observed calling convention, mangling, and object-model behavior against GCC C++ output.

## Risks
The file targets ABI edge cases such as vector registers, complex scalars, virtual dispatch, or template mangling, all of which are historically prone to backend- and platform-specific regressions.

## Test/build signals
The main signal is successful compilation, linkage with the intended companion test, and execution without symbol, ABI, or contract mismatches.