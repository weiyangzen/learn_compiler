# Research: sources/gcc/gcc/testsuite/gdc.test/runnable_cxx/extra-files/stdint.cpp

## Purpose
Verifies that `stdint.h` typedefs map to the expected mangled C++ signatures when exposed to D code.

## Important APIs/data structures
Primary entry points or helpers defined in the file are `testCppI8Mangle`, `testCppI16Mangle`, `testCppI32Mangle`, `testCppI64Mangle`, `testCppIntPtrMangle`, `testCppIntMaxMangle`.

## Control flow
The file exposes `testCppI8Mangle` as its first concrete entry point and routes the test through a short sequence of setup, callback/descriptor work, and invariant checking.

## Dependencies
Header dependencies visible in the file are `stdint.h`.

## Integration points
This file is integrated through the GDC runnable C++ interop harness: D-side tests import or link against these C++ symbols and compare the observed calling convention, mangling, and object-model behavior against GCC C++ output.

## Risks
The main risk is silent contract drift between this helper and its companion test unit, because most semantics are encoded as assumptions rather than negotiated interfaces.

## Test/build signals
The main signal is successful compilation, linkage with the intended companion test, and execution without symbol, ABI, or contract mismatches.