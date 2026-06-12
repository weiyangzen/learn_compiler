# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/uzpq_1.c

## Purpose
This file is an AArch64 SVE2 regression or pattern test for `uzpq_1`. Depending on the directives in the body, it either compiles and scans generated assembly or runs a target-gated executable to confirm that the vector transformation behaves correctly on hardware.

## Important APIs/Data Structures
Headers/helper units: `<arm_sve.h>` Visible vector/scalar types: `svuint8_t`, `fixed_uint8_t`, `svbfloat16_t`, `fixed_bfloat16_t`, `svfloat32_t`, `fixed_float32_t`, `svint64_t`, `fixed_int64_t`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_sve.h>`. Because this is an SVE2-focused test, it also depends on the AArch64 backend recognizing SVE/SVE2 ACLE headers, vector modes, and instruction patterns consistently across optimization passes.

## Integration Points
It integrates with the shared `check-function-bodies` mechanism, so the inline comment regexes become the contract between the source and GCC’s emitted assembly.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-options "-O2 -msve-vector-bits=256"`. Inline comments further document expected behavior, for example: `	trn1	z0\.d, z0\.d, z1\.d` | `	trn2	z0\.d, z0\.d, z1\.d` | `	uzpq1	z0\.s, z0\.s, z1\.s`.
