# Research: sources/gcc/gcc/testsuite/gdc.test/runnable_cxx/extra-files/abi_tags.cpp

## Purpose
This C++ source is a GDC runnable C++ companion file that exposes ABI-sensitive functions, classes, or templates to mixed D/C++ tests.

## Important APIs/Data Structures
Important callable entry points include `Tagged3`, `Tagged4`, `func0`, `func1`, `func2`, `func3`, `func4`, `func5`, `func6`, `func7`. Notable data structures or declarations include struct [[gnu::abi_tag("tag1")]] Tagged1 {}; and struct [[gnu::abi_tag("tag2")]] Tagged2 {};.

## Control Flow
Most functions are straight-line declarations or tiny helpers. The important behavior is the imported type shape, calling convention, or symbol presence rather than complex local control flow.

## Dependencies
The fixture depends on the enclosing GDC testsuite bucket and on the D-side testcase that imports or links it. Many files also rely on standard C/C++ library headers, runtime helpers, or shell tools named directly in the source.

## Integration Points
These files integrate at the GDC frontend and ABI boundary: they are compiled or read alongside D tests to validate ImportC, file-import, runtime C interop, or mixed D/C++ calling conventions.

## Risks
The fixtures are intentionally minimal and therefore brittle. Small changes to name mangling, pragma propagation, struct layout, symbol visibility, path normalization, or runtime library selection can invalidate them quickly.

## Test/Build Signals
Most of these files have no inline DejaGNU directives, so the signal comes from the surrounding GDC harness: successful import/compilation for compilable tests, deliberate rejection for fail-compilation tests, or runtime assertions and symbol inspections for runnable tests.
