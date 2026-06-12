# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/copysign-pr118892.c

## Purpose
This file is a floating-point sign-manipulation codegen test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-Ofast".

## Important APIs/Data Structures
Compiler builtins: __builtin_fabs, __builtin_memcpy Key functions or function families: f

## Control Flow
Control flow is intentionally shallow: 1 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=1.

## Dependencies
DejaGNU directives used: do, options

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-Ofast"
