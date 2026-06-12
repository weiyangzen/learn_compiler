# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bti-4.c

## Purpose
This file is a branch protection / BTI regression test in GCC's AArch64 testsuite. It drives a `compile` test with additional options "-mbranch-protection=none" { target { default_branch_protection; per-function target attributes branch-protection=bti,arch=armv8.3-a. Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: retbr_trampolines, __attribute__ Target attribute strings: branch-protection=bti,arch=armv8.3-a

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are if=6, return=4.

## Dependencies
DejaGNU directives used: additional-options, do, final Per-function target gating depends on `branch-protection=bti,arch=armv8.3-a` strings being accepted by the AArch64 backend.

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct.

## Test/Build Signals
`dg-do`: compile `dg-additional-options`: "-mbranch-protection=none" { target { default_branch_protection `dg-final` checks include scan-assembler "\.LTRAMP0:\n\thint\t34".
