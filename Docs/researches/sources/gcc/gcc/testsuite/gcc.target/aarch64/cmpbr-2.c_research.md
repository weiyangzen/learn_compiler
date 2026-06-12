# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/cmpbr-2.c

## Purpose
This file is a compare/branch instruction selection test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2".

## Important APIs/Data Structures
Typedefs/vector aliases: g, h, j, k, l Compiler builtins: __builtin_clzll Pragmas: GCC target "+cmpbr" Key functions or function families: f

## Control Flow
Control flow is intentionally shallow: 1 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are if=12, return=6.

## Dependencies
DejaGNU directives used: do, options

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2"
