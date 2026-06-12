# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/crypto-alias-1.c

## Purpose
This file is a target-feature alias test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-mcpu=ampere1".

## Important APIs/Data Structures
Key functions or function families: __attribute__, foo

## Control Flow
Control flow is intentionally shallow: 2 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=2.

## Dependencies
DejaGNU directives used: do, options

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
The main risk is overfitting to a single code-generation pattern when multiple equivalent encodings could be acceptable on future backends.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-mcpu=ampere1"
