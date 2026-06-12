# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/target_attr_3.c

## Purpose
This file is an AArch64 backend test for `target_attr_3` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Locally defined entry points/helpers: `test`, `test2`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `test`, `test2`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. This case is tied to backend option parsing, relocation models, or target attributes, so platform-specific defaults can invalidate assumptions if toolchain configuration changes.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O2 -mno-fix-cortex-a53-835769 -march=armv8-a -mcpu=generic -save-temps"`; `dg-final { scan-assembler-times "between mem op and" 1 }`. Code-level signal comes from the presence of `test`, `test2`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Check that the attribute overrides the command line option` | `and the fix is applied once.` | `No clobbers.`.
