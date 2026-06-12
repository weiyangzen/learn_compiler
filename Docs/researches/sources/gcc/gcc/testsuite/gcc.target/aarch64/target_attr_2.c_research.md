# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/target_attr_2.c

## Purpose
This file is an AArch64 backend test for `target_attr_2` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Locally defined entry points/helpers: `baz`, `baz2`, `baz3`, `baz4`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `baz`, `baz2`, `baz3`, `baz4`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
The file integrates primarily through standard DejaGnu compile/run hooks and the AArch64 target backend that the test is intended to constrain.

## Risks
This case is tied to backend option parsing, relocation models, or target attributes, so platform-specific defaults can invalidate assumptions if toolchain configuration changes.

## Test/Build Signals
Harness directives: `dg-do assemble`; `dg-options "-O2 -mcpu=cortex-a57 -march=armv8-a -ftree-vectorize -fdump-tree-vect-all"`; `dg-final { scan-tree-dump-not "vectorized 1 loops" "vect" }`. Code-level signal comes from the presence of `baz`, `baz2`, `baz3`, `baz4`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `The various ways to turn off simd availability should` | `turn off vectorization.`.
