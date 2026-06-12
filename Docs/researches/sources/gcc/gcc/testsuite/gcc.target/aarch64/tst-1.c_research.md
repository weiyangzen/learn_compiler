# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/tst-1.c

## Purpose
This file is an AArch64 backend test for `tst-1` in the GCC testsuite. It captures a specific code-generation, ABI, or runtime contract that the AArch64 port must continue to satisfy.

## Important APIs/Data Structures
Locally defined entry points/helpers: `test_si`, `test_si_tbnz`, `test_si_tbz`, `test_di`, `test_di_tbnz`, `test_di_tbz` Notable file-scope objects: `result`

## Control Flow
The file primarily exists to compile under specific AArch64 options and then let DejaGnu scan the resulting assembly. The C control flow is intentionally lightweight because the point is to steer the compiler into a recognizable backend pattern, not to build a large functional program. Named functions involved in that flow include `test_si`, `test_si_tbnz`, `test_si_tbz`, `test_di`, `test_di_tbnz`, `test_di_tbz`.

## Dependencies
The test depends on the GCC DejaGnu testsuite harness for `dg-do`, option injection, and final assembly or runtime checks.

## Integration Points
The file integrates primarily through standard DejaGnu compile/run hooks and the AArch64 target backend that the test is intended to constrain.

## Risks
The main risk is that the test is intentionally narrow and may only cover one optimizer path, leaving nearby lowering variants untested.

## Test/Build Signals
Harness directives: `dg-do compile`; `dg-options "-O2"`. Code-level signal comes from the presence of `test_si`, `test_si_tbnz`, `test_si_tbz`, `test_di`, `test_di_tbnz`, `test_di_tbz`, which is where the backend pattern or runtime expectation is exercised.
