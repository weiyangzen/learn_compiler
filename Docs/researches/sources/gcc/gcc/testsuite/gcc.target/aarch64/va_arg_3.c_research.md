# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/va_arg_3.c

## Purpose
This file is an AArch64 backend test for `va_arg_3` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Locally defined entry points/helpers: `foo`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `foo`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract. Saved temporary cleanup shows that the test also touches the harness path that preserves assembler output for inspection and then removes it after validation.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O2 --save-temps"`; `dg-final { scan-assembler-not "x7" }`; `dg-final { scan-assembler-not "q7" }`; `dg-final { cleanup-saved-temps }`. Code-level signal comes from the presence of `foo`, which is where the backend pattern or runtime expectation is exercised.
