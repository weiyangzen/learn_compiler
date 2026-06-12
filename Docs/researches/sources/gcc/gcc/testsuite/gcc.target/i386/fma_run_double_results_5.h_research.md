# Research: sources/gcc/gcc/testsuite/gcc.target/i386/fma_run_double_results_5.h

## Purpose
This header is golden data for the `double` FMA runtime tests. It contributes 16 named `res_test....` arrays that the including harness compares against computed results after the driver selects `TYPE` and scenario-specific setup headers.

## Important APIs/data structures
The core data structure is the family of `res_test0000, res_test0001, res_test0010, res_test0011, res_test0100, res_test0101, res_test0110, res_test0111, res_test1000, res_test1001, res_test1010, res_test1011, res_test1100, res_test1101, res_test1110, res_test1111` arrays, each with 32 `TYPE` elements. The only API surface is the include guard plus the expectation that an includer defines `TYPE` before including the header.

## Control flow
There is no standalone control flow here. The preprocessor injects the result tables into a separately compiled runtime harness, and that harness iterates over generated test vectors and compares each computed FMA result against these arrays.

## Dependencies
The header additionally depends on an includer that defines `TYPE` and on the matching scenario or harness headers that know how to consume `res_test....` arrays.

## Integration points
This file plugs into the shared FMA test stack rather than standing alone: scenario headers define operands, result headers define golden outputs, and common harness headers compile and verify the test matrix.

## Risks
The main risk is silent drift between the hard-coded golden tables and the operand-generation logic in the paired FMA headers. Because the arrays are raw constants, a wrong `TYPE`, wrong lane count, or off-by-one in the shared harness can invalidate the test without any self-description in this file.

## Test/build signals
There are no local `dg-*` directives here because the header is consumed transitively by the corresponding FMA runtime driver and validated there.
