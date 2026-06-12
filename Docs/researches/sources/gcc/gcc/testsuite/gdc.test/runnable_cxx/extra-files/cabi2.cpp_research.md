# Research: sources/gcc/gcc/testsuite/gdc.test/runnable_cxx/extra-files/cabi2.cpp

## Purpose
This C++ source is a GDC runnable C++ companion file that exposes ABI-sensitive functions, classes, or templates to mixed D/C++ tests.

## Important APIs/Data Structures
Important callable entry points include `ctest1`, `ctest2`, `ctest3`, `ctest4`, `ctest5`, `ctest6`, `ctest10`, `ctest7`, `ctest8`, `ctest9`. Notable data structures or declarations include struct Foo1 { char c; }; and struct Foo1 ctest1(). The file depends on standard headers such as `assert.h`. It also exercises pragma state like `pack(push, 1)`, `pack(pop)`.

## Control Flow
Execution is mostly straight-line, with assertions acting as the oracle for ABI and interop correctness at runtime.

## Dependencies
The fixture depends on the enclosing GDC testsuite bucket and on the D-side testcase that imports or links it. Many files also rely on standard C/C++ library headers, runtime helpers, or shell tools named directly in the source.

## Integration Points
These files integrate at the GDC frontend and ABI boundary: they are compiled or read alongside D tests to validate ImportC, file-import, runtime C interop, or mixed D/C++ calling conventions.

## Risks
The fixtures are intentionally minimal and therefore brittle. Small changes to name mangling, pragma propagation, struct layout, symbol visibility, path normalization, or runtime library selection can invalidate them quickly.

## Test/Build Signals
Most of these files have no inline DejaGNU directives, so the signal comes from the surrounding GDC harness: successful import/compilation for compilable tests, deliberate rejection for fail-compilation tests, or runtime assertions and symbol inspections for runnable tests.
