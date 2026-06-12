# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/branch-protection-attr-2.c

## Purpose
This file is a branch protection / BTI regression test in GCC's AArch64 testsuite. It drives a `"compile"` test with per-function target attributes branch-protection=pac-ret+leaf,branch-protection=none, branch-protection=pac-ret,branch-protection=none. Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: __attribute__ Target attribute strings: branch-protection=pac-ret+leaf,branch-protection=none, branch-protection=pac-ret,branch-protection=none

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe.

## Dependencies
DejaGNU directives used: do, final Per-function target gating depends on `branch-protection=pac-ret+leaf,branch-protection=none, branch-protection=pac-ret,branch-protection=none` strings being accepted by the AArch64 backend.

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct.

## Test/Build Signals
`dg-do`: "compile" `dg-final` checks include scan-assembler-not "\tautiasp\t", scan-assembler-not "\tpaciasp\t".
