# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/convert.h

## Purpose
This file is a GCC `gcc.dg` regression test for fixed-point extension semantics and conversions. The source shape itself is the stimulus, with no extra runtime harness inside the file body.

## Important APIs/Data Structures
- Macro `CONV` drives repeated test cases or expected constants.
- Macro `CONV2` drives repeated test cases or expected constants.
- Macro `CONV_INT` drives repeated test cases or expected constants.
- Macro `CONV_INT2` drives repeated test cases or expected constants.

## Control Flow
There is no meaningful runtime path; top-level declarations and directives are the actual test stimulus.

## Dependencies
- Depends primarily on the DejaGnu `gcc.dg` harness and the compiler front end handling this translation unit.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.
- Runtime checks integrate with the harness by aborting on failure instead of printing diagnostics.

## Risks
- Fixed-point support varies by target and mode configuration, so missing extension support can mask or skew failures.

## Test/Build Signals
- No explicit `dg-*` directives are present in the file body; the signal comes from the source shape itself.
