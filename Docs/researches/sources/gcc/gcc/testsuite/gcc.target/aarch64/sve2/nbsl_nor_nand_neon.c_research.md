# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/nbsl_nor_nand_neon.c

## Purpose
This file is an AArch64 SVE2 regression or pattern test for `nbsl_nor_nand_neon`. Depending on the directives in the body, it either compiles and scans generated assembly or runs a target-gated executable to confirm that the vector transformation behaves correctly on hardware.

## Important APIs/Data Structures
Headers/helper units: `<arm_neon.h>` Locally defined macros: `NAND`, `NOR` Locally defined entry points/helpers: `nand_d`, `nand_d_mp`, `nor_d`, `nor_d_mp`, `nand_q`, `nand_q_mp`, `nor_q`, `nor_q_mp`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `nand_d`, `nand_d_mp`, `nor_d`, `nor_d_mp`, `nand_q`, `nand_q_mp`, `nor_q`, `nor_q_mp`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<arm_neon.h>`. Because this is an SVE2-focused test, it also depends on the AArch64 backend recognizing SVE/SVE2 ACLE headers, vector modes, and instruction patterns consistently across optimization passes.

## Integration Points
It integrates with the shared `check-function-bodies` mechanism, so the inline comment regexes become the contract between the source and GCC’s emitted assembly.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-options "-O2"`. Code-level signal comes from the presence of `nand_d`, `nand_d_mp`, `nor_d`, `nor_d_mp`, `nand_q`, `nand_q_mp`, `nor_q`, `nor_q_mp`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `	nbsl	z0.d, z0.d, z1.d, z1.d` | `nand_d_mp:` | `	movprfx	z0, z1`.
