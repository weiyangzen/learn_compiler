# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/tst_1.c

## Purpose
This file is an AArch64 backend test for `tst_1` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Locally defined entry points/helpers: `tst_si_test1`, `tst_si_test2`, `tst_si_test3`, `tst_di_test1`, `tst_di_test2`, `tst_di_test3`, `main` Notable file-scope objects: `s64`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code. Named functions involved in that flow include `tst_si_test1`, `tst_si_test2`, `tst_si_test3`, `tst_di_test1`, `tst_di_test2`, `tst_di_test3`, `main`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-options "-O2 --save-temps -fno-inline"`; `dg-final { scan-assembler-times "tst\tw\[0-9\]+, w\[0-9\]+" 2 }`; `dg-final { scan-assembler "tst\tw\[0-9\]+, -1717986919" }`; `dg-final { scan-assembler "tst\tw\[0-9\]+, w\[0-9\]+, lsl 3" }`; `dg-final { scan-assembler-times "tst\tx\[0-9\]+, x\[0-9\]+" 2 }`; `dg-final { scan-assembler "tst\tx\[0-9\]+, -6148914691236517206" }`; `dg-final { scan-assembler "tst\tx\[0-9\]+, x\[0-9\]+, lsl 3" }`. Code-level signal comes from the presence of `tst_si_test1`, `tst_si_test2`, `tst_si_test3`, `tst_di_test1`, `tst_di_test2`, `tst_di_test3`, `main`, which is where the backend pattern or runtime expectation is exercised.
