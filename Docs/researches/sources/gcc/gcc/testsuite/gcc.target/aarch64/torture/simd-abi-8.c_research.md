# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/torture/simd-abi-8.c

## Purpose
This file is a torture-style AArch64 regression test for `simd-abi-8`. Its purpose is to keep a previously observed bug, ABI edge case, or optimizer interaction from regressing across optimization levels and backend rewrites.

## Important APIs/Data Structures
Headers/helper units: `<arm_neon.h>` Key intrinsic calls: `volatile` Locally defined entry points/helpers: `g`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `g`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_neon.h>`. Execution or validation is also conditioned on effective-target predicates so the case only runs where the required ISA, TLS model, code model, or hardware feature is available.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-std=gnu99"`; `dg-require-effective-target aarch64_little_endian`; `dg-final { scan-assembler {\tld[pr]\tq} }`; `dg-final { scan-assembler {\tst[pr]\tq} }`. Code-level signal comes from the presence of `g`, which is where the backend pattern or runtime expectation is exercised.
