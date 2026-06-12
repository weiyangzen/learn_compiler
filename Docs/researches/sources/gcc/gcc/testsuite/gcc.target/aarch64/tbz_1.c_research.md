# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/tbz_1.c

## Purpose
This file is an AArch64 backend test for `tbz_1` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Headers/helper units: `<stdbool.h>` Locally defined entry points/helpers: `g1`, `g2`, `g3_ge`, `g3_gt`, `g3_lt`, `g3_le`, `g5`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `g1`, `g2`, `g3_ge`, `g3_gt`, `g3_lt`, `g3_le`, `g5`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `<stdbool.h>`.

## Integration Points
It integrates with the shared `check-function-bodies` mechanism, so the inline comment regexes become the contract between the source and GCC’s emitted assembly.

## Risks
The largest maintenance risk is over-specifying exact assembly syntax or instruction counts; harmless scheduling, register allocation, or spelling changes can break the test without indicating a real semantic regression.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-additional-options "-O2 -std=c99  -fno-unwind-tables -fno-asynchronous-unwind-tables"`. Code-level signal comes from the presence of `g1`, `g2`, `g3_ge`, `g3_gt`, `g3_lt`, `g3_le`, `g5`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `	tbnz	w[0-9]+, #?0, .L([0-9]+)` | `	tbz	w[0-9]+, #?0, .L([0-9]+)` | `	tbnz	w[0-9]+, #?31, .L[0-9]+`.
