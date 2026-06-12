# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/branch-protection-option-2.c

## Purpose
This file is a branch protection / BTI regression test in GCC's AArch64 testsuite. It drives a `"compile"` test with compiler options "-mbranch-protection=pac-ret+leaf -mbranch-protection=none". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: foo2

## Control Flow
Control flow is intentionally shallow: 1 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct.

## Test/Build Signals
`dg-do`: "compile" `dg-options`: "-mbranch-protection=pac-ret+leaf -mbranch-protection=none" `dg-final` checks include scan-assembler-not "\tautiasp\t", scan-assembler-not "\tpaciasp\t".
