# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vaddv-intrinsic-compile.c

## Purpose
This file is an AArch64 backend test for `vaddv-intrinsic-compile` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Headers/helper units: `"arm_neon.h"`, `"vaddv-intrinsic.x"`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"arm_neon.h"`, `"vaddv-intrinsic.x"`.

## Integration Points
It relies on shared `.x`/`.h` support files for reusable helper code, macros, or common expectations, tying this case into a broader target-specific test family. Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O3"`; `dg-final { scan-assembler "faddp\\ts\[0-9\]+"}`; `dg-final { scan-assembler-times "faddp\\tv\[0-9\]+\.4s" 2}`; `dg-final { scan-assembler "faddp\\td\[0-9\]+"}`.
