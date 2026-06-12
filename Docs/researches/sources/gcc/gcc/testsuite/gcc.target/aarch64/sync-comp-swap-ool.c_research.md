# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sync-comp-swap-ool.c

## Purpose
This file is an AArch64 backend test for `sync-comp-swap-ool` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Headers/helper units: `"sync-comp-swap.x"`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks. Source-level dependencies include `"sync-comp-swap.x"`.

## Integration Points
It relies on shared `.x`/`.h` support files for reusable helper code, macros, or common expectations, tying this case into a broader target-specific test family.

## Risks
The main risk is that the test is intentionally narrow and may only cover one optimizer path, leaving nearby lowering variants untested.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-march=armv8-a+nolse -O2 -fno-ipa-icf -moutline-atomics"`.
