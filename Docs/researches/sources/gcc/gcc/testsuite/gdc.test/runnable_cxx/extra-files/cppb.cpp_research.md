# Research: sources/gcc/gcc/testsuite/gdc.test/runnable_cxx/extra-files/cppb.cpp

## Purpose
Provides a broad C++ helper surface for the GDC runnable C++ interoperability tests, covering argument passing, virtual dispatch, object creation, small aggregate returns, overload resolution, and ABI-sensitive struct layouts.

## Important APIs/data structures
Named data structures include `foo5`, `A11802`, `B11802`, `S13955a`, `S13955b`, `S13955c`, `S13955d`, `Struct10071`, `elem9`, `MyStructType`. Primary entry points or helpers defined in the file are `foob`, `bar`, `getD`, `callE`, `foo4`, `getFoo`, `newBar`, `test11802x`, `foo6`, `foo6_2`. Notable local macros/constants include `TEST_UNICODE`.

## Control flow
The file exposes `foob` as its first concrete entry point and routes the test through a short sequence of setup, callback/descriptor work, and invariant checking. Assertions and abort-style guards are used as the terminal oracle, so any ABI, metadata, or value mismatch fails the test immediately instead of trying to recover.

## Dependencies
Header dependencies visible in the file are `stdio.h`, `stdint.h`, `assert.h`, `exception`, `cstdarg`, `string`, `cppb.h`, `memory`, `vector`, `stdexcept`.

## Integration points
This file is integrated through the GDC runnable C++ interop harness: D-side tests import or link against these C++ symbols and compare the observed calling convention, mangling, and object-model behavior against GCC C++ output. `extern "C"` entry points deliberately provide unmangled cross-language symbols for foreign callers.

## Risks
The code assumes exact ABI and metadata behavior; there is no soft recovery path, so minor layout or calling-convention drift becomes an immediate hard failure. The file targets ABI edge cases such as vector registers, complex scalars, virtual dispatch, or template mangling, all of which are historically prone to backend- and platform-specific regressions.

## Test/build signals
Success is implicit: the file contributes no rich output and instead relies on the absence of `assert`/`abort` failures during the companion test run. Diagnostic prints are present mainly for debugging unexpected descriptor or value states, which is useful when the testsuite captures stderr/stdout on failure.
