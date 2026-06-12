# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bitint-sizes.c

## Purpose
This file is a AArch64 _BitInt ABI/layout regression test in GCC's AArch64 testsuite. It drives a `run { target bitint` test with additional options "-std=c23". A small runtime path is present so the test can reject wrong-code with `abort()` instead of relying only on pattern matching.

## Important APIs/Data Structures
Preprocessor helpers: CHECK_SIZE Compiler builtins: __builtin_abort Key functions or function families: calc_size, main

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=6, return=6. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
DejaGNU directives used: additional-options, do

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
The main risk is overfitting to a single code-generation pattern when multiple equivalent encodings could be acceptable on future backends.

## Test/Build Signals
`dg-do`: run { target bitint `dg-additional-options`: "-std=c23"
