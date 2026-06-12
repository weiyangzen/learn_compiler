# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/f16_movs_1.c

## Purpose
This file is a constant materialization test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-fno-inline -O2".

## Important APIs/Data Structures
Compiler builtins: __builtin_printf Key functions or function families: func2, main

## Control Flow
Control flow is intentionally shallow: 2 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are for=1, return=2.

## Dependencies
Direct includes: arm_neon.h DejaGNU directives used: do, options, output

## Integration Points
It also exercises the target intrinsic headers, so frontend type checking and backend lowering are both in play.

## Risks
Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-fno-inline -O2"
