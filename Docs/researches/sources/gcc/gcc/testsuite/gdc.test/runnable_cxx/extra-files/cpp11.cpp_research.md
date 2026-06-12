# Research: sources/gcc/gcc/testsuite/gdc.test/runnable_cxx/extra-files/cpp11.cpp

## Purpose
This C++ source is a GDC runnable C++ companion file that exposes ABI-sensitive functions, classes, or templates to mixed D/C++ tests.

## Important APIs/Data Structures
Important callable entry points include `testnull`, `testnullnull`, `test19658_i8`, `test19658_u8`, `test19658_i16`, `test19658_u16`, `test19658_i32`, `test19658_u32`, `test19658_i64`, `test19658_u64`. Notable data structures or declarations include enum class i8_19658 : std::int8_t; and enum class u8_19658 : std::uint8_t;. The file depends on standard headers such as `assert.h`.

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
