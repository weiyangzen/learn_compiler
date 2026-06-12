# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/uxtl-combine-4.c

## Purpose
This file is an AArch64 backend test for `uxtl-combine-4` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Locally defined macros: `SIGN`, `TYPE1`, `TYPE2` Locally defined entry points/helpers: `d2`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `d2`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do assemble`; `dg-options "-O3 --save-temps --param=vect-epilogues-nomask=0"`; `dg-final { scan-assembler-not {\tzip1\t} }`; `dg-final { scan-assembler-not {\tzip2\t} }`; `dg-final { scan-assembler-times {\tsxtl\t} 1 }`; `dg-final { scan-assembler-times {\tsxtl2\t} 1 }`. Code-level signal comes from the presence of `d2`, which is where the backend pattern or runtime expectation is exercised.
