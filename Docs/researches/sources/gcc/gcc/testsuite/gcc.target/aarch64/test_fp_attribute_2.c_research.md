# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/test_fp_attribute_2.c

## Purpose
This file is an AArch64 backend test for `test_fp_attribute_2` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Locally defined entry points/helpers: `leaf`, `non_leaf_1`, `non_leaf_2`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `leaf`, `non_leaf_1`, `non_leaf_2`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O0 -fomit-frame-pointer -fno-inline --save-temps"`; `dg-final { scan-assembler-times "stp\tx29, x30, \\\[sp, -\[0-9\]+\\\]!" 2 }`. Code-level signal comes from the presence of `leaf`, `non_leaf_1`, `non_leaf_2`, which is where the backend pattern or runtime expectation is exercised.
