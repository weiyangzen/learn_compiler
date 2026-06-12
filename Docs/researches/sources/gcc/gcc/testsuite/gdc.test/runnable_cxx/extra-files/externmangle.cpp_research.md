# Research: sources/gcc/gcc/testsuite/gdc.test/runnable_cxx/extra-files/externmangle.cpp

## Purpose
Exercises C++ name mangling for templates, nested templates, member functions, qualifiers, arrays, varargs, statics, and integer-width types so GDC can match GCC C++ symbol spelling.

## Important APIs/data structures
Named data structures include `Foo`, `Boo`, `Test3`, `Goo`, `Xoo`, `P1`, `Mem`, `P2`, `Test20`, `Array`. Primary entry points or helpers defined in the file are `test1`, `test2`, `test3`, `test4`, `test5`, `Goo::test6`, `Goo::test7`, `test8`, `test9`, `Test10Ctor`.

## Control flow
The file exposes `test1` as its first concrete entry point and routes the test through a short sequence of setup, callback/descriptor work, and invariant checking.

## Dependencies
Header dependencies visible in the file are `stddef.h`, `stdint.h`.

## Integration points
This file is integrated through the GDC runnable C++ interop harness: D-side tests import or link against these C++ symbols and compare the observed calling convention, mangling, and object-model behavior against GCC C++ output.

## Risks
The file targets ABI edge cases such as vector registers, complex scalars, virtual dispatch, or template mangling, all of which are historically prone to backend- and platform-specific regressions.

## Test/build signals
The main signal is successful compilation, linkage with the intended companion test, and execution without symbol, ABI, or contract mismatches.