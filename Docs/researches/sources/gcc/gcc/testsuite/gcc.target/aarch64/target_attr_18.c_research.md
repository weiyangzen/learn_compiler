# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/target_attr_18.c

## Purpose
This file is an AArch64 backend test for `target_attr_18` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Locally defined entry points/helpers: `bar`, `bam`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `bar`, `bam`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
The file integrates primarily through standard DejaGnu compile/run hooks and the AArch64 target backend that the test is intended to constrain.

## Risks
This case is tied to backend option parsing, relocation models, or target attributes, so platform-specific defaults can invalidate assumptions if toolchain configuration changes.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O2 -save-temps -mstrict-align"`. Code-level signal comes from the presence of `bar`, `bam`, which is where the backend pattern or runtime expectation is exercised. Inline comments further document expected behavior, for example: `This is a copy of target_attr_6.c to instead check no-strict-align.` | `Inlining strict-align functions into non-strict align` | `functions is not allowed.`.
