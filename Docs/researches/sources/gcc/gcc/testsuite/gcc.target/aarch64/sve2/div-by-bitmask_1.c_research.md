# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/div-by-bitmask_1.c

## Purpose
This file is an AArch64 SVE2 regression or pattern test for `div-by-bitmask_1`. Depending on the directives in the body, it either compiles and scans generated assembly or runs a target-gated executable to confirm that the vector transformation behaves correctly on hardware.

## Important APIs/Data Structures
Headers/helper units: `<stdint.h>` Visible vector/scalar types: `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t` Locally defined entry points/helpers: `draw_bitmap1`, `draw_bitmap2`, `draw_bitmap3`, `draw_bitmap4`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `draw_bitmap1`, `draw_bitmap2`, `draw_bitmap3`, `draw_bitmap4`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<stdint.h>`. Because this is an SVE2-focused test, it also depends on the AArch64 backend recognizing SVE/SVE2 ACLE headers, vector modes, and instruction patterns consistently across optimization passes.

## Integration Points
It integrates with the shared `check-function-bodies` mechanism, so the inline comment regexes become the contract between the source and GCC’s emitted assembly.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-additional-options "-O2 -std=c99"`. Code-level signal comes from the presence of `draw_bitmap1`, `draw_bitmap2`, `draw_bitmap3`, `draw_bitmap4`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `draw_bitmap1:` | `	mul	z[0-9]+.h, z[0-9]+.h, z[0-9]+.h` | `	addhnb	z[0-9]+.b, z[0-9]+.h, z[0-9]+.h`.
