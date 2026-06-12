# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vbslq_f64_2.c

## Purpose
This file exists to test vbslq_f64 can be folded. It is a GCC AArch64 testsuite case under the `aarch64_general` family and uses the DejaGnu harness to lock in code-generation or runtime behavior for `vbslq_f64_2`.

## Important APIs/Data Structures
Headers/helper units: `<arm_neon.h>` Key intrinsic calls: `vbslq_f32` Locally defined entry points/helpers: `half_fold_me`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `half_fold_me`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_neon.h>`.

## Integration Points
Its main integration point with the backend is the final assembler scan, which checks whether pattern recognition, instruction selection, and sometimes CFI emission matched the expected backend contract.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do assemble`; `dg-options "--save-temps -O3"`; `dg-final { scan-assembler-not "bsl\\tv" }`; `dg-final { scan-assembler-not "bit\\tv" }`; `dg-final { scan-assembler-not "bif\\tv" }`; `dg-final { scan-assembler "bic\\tv" }`. Code-level signal comes from the presence of `half_fold_me`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `Test vbslq_f64 can be folded.` | `Should fold out one half of the BSL, leaving just a BIC.`.
