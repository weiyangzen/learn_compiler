# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bti-1.c

## Purpose
This file is a branch protection / BTI regression test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-Os -dA"; additional options "-mbranch-protection=standard" { target { ! default_branch_protection; effective-target gates lp64. Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: f_jump_table, f_label_address

## Control Flow
Control flow is intentionally shallow: 2 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are for=1, switch=1, goto=1, return=3. Both structured branching and computed-control-flow appear, which is typical for BTI and indirect-branch coverage tests.

## Dependencies
DejaGNU directives used: additional-options, do, final, options, require-effective-target

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-Os -dA" `dg-additional-options`: "-mbranch-protection=standard" { target { ! default_branch_protection `dg-require-effective-target`: lp64 `dg-final` checks include scan-assembler-times "hint\t25 // paciasp" 1, scan-assembler-times "hint\t29 // autiasp" 1, scan-assembler-times "hint\t34 // bti c" 1, scan-assembler-times "hint\t36 // bti j" 12.
