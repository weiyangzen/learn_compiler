# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/test_frame_17.c

## Purpose
This file exists to test reuse of stack adjustment temporaries. It is a GCC AArch64 testsuite case under the `aarch64_general` family and uses the DejaGnu harness to lock in code-generation or runtime behavior for `test_frame_17`.

## Important APIs/Data Structures
Locally defined entry points/helpers: `reuse_mov`, `no_reuse_mov_live`, `no_reuse_mov`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `reuse_mov`, `no_reuse_mov_live`, `no_reuse_mov`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O2 -fno-stack-protector"`; `dg-final { scan-assembler-times "mov\tx12, \[0-9\]+" 5 }`. Code-level signal comes from the presence of `reuse_mov`, `no_reuse_mov_live`, `no_reuse_mov`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Test reuse of stack adjustment temporaries.` | `Should only use 1 mov and re-use it.` | `Should use 2 movs because x12 is live.`.
