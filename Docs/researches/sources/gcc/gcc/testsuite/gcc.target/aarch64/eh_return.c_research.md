# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/eh_return.c

## Purpose
This file is a exception-return lowering test in GCC's AArch64 testsuite. It drives a `run` test with compiler options "-O2 -fno-inline"; additional options "-mbranch-protection=pac-ret+leaf+gcs" { target { default_branch_protection. A small runtime path is present so the test can reject wrong-code with `abort()` instead of relying only on pattern matching.

## Important APIs/Data Structures
Compiler builtins: __builtin_alloca, __builtin_eh_return Key functions or function families: eh0, eh1, eh2a, eh2, continuation, fail, do_test1, do_test2, main

## Control Flow
Control flow is intentionally shallow: 9 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are if=6. Where runtime checking is used, the success path falls through and any mismatch terminates with `abort()`.

## Dependencies
Direct includes: stdlib.h, stdio.h DejaGNU directives used: additional-options, do, options

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: run `dg-options`: "-O2 -fno-inline" `dg-additional-options`: "-mbranch-protection=pac-ret+leaf+gcs" { target { default_branch_protection
