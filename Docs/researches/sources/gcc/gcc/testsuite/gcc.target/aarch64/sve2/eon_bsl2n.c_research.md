# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/eon_bsl2n.c

## Purpose
This file is an AArch64 SVE2 regression or pattern test for `eon_bsl2n`. Depending on the directives in the body, it either compiles and scans generated assembly or runs a target-gated executable to confirm that the vector transformation behaves correctly on hardware.

## Important APIs/Data Structures
Headers/helper units: `<arm_neon.h>`, `<arm_sve.h>` Locally defined macros: `EON` Visible vector/scalar types: `svuint64_t` Locally defined entry points/helpers: `eon_d`, `eon_d_mp`, `eon_q`, `eon_q_mp`, `eon_z`, `eon_z_mp`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `eon_d`, `eon_d_mp`, `eon_q`, `eon_q_mp`, `eon_z`, `eon_z_mp`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_neon.h>`, `<arm_sve.h>`. Because this is an SVE2-focused test, it also depends on the AArch64 backend recognizing SVE/SVE2 ACLE headers, vector modes, and instruction patterns consistently across optimization passes.

## Integration Points
It integrates with the shared `check-function-bodies` mechanism, so the inline comment regexes become the contract between the source and GCC’s emitted assembly.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-options "-O2"`. Code-level signal comes from the presence of `eon_d`, `eon_d_mp`, `eon_q`, `eon_q_mp`, `eon_z`, `eon_z_mp`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `	bsl2n	z0.d, z0.d, z0.d, z1.d` | `eon_d_mp:` | `	movprfx	z0, z1`.
