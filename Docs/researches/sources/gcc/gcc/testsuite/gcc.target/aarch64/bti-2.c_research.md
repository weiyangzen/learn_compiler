# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bti-2.c

## Purpose
This file is a branch protection / BTI regression test in GCC's AArch64 testsuite. It drives a `run` test with additional options "-mbranch-protection=standard" { target { ! default_branch_protection; effective-target gates lp64, aarch64_bti_hw.

## Important APIs/Data Structures
Key functions or function families: f1, f2, __attribute__, main

## Control Flow
Control flow is intentionally shallow: 4 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=4.

## Dependencies
DejaGNU directives used: additional-options, do, require-effective-target

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
The main risk is overfitting to a single code-generation pattern when multiple equivalent encodings could be acceptable on future backends.

## Test/Build Signals
`dg-do`: run `dg-additional-options`: "-mbranch-protection=standard" { target { ! default_branch_protection `dg-require-effective-target`: lp64, aarch64_bti_hw
