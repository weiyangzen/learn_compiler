# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/test_frame_6.c

## Purpose
This file is an AArch64 backend test for `test_frame_6` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Headers/helper units: `"test_frame_common.h"` Locally defined entry points/helpers: `t_frame_run`

## Control Flow
This is a runtime test: `main` or a small helper sequence constructs inputs, invokes the code under test, and aborts if lane values or scalar results do not match the expected behavior. Any surrounding target predicates in `dg-do run` gate execution to hardware or simulator configurations that can actually execute the generated code. Named functions involved in that flow include `t_frame_run`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"test_frame_common.h"`.

## Integration Points
It relies on shared `.x`/`.h` support files for reusable helper code, macros, or common expectations, tying this case into a broader target-specific test family. Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression. Runtime cases are sensitive to target availability and can fail for environment reasons such as missing hardware support, simulator differences, or ABI mismatches rather than a true compiler bug.

## Test/Build Signals
Harness directives: `dg-do run`; `dg-options "-O2 -fomit-frame-pointer --save-temps -fno-stack-protector"`; `dg-final { scan-assembler-times "str\tx30, \\\[sp\\\]" 1 }`; `dg-final { scan-assembler "ldr\tx30, \\\[sp\\\]" }`; `dg-final { scan-assembler "ldr\tx30, \\\[sp\\\]," }`. Code-level signal comes from the presence of `t_frame_run`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `-fomit-frame-pointer.` | `without outgoing.` | `total frame size > 512.`.
