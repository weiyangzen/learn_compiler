# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/branch-protection-attr.c

## Purpose
This file is a branch protection / BTI regression test in GCC's AArch64 testsuite. It drives a `"compile"` test with per-function target attributes branch-protection=leaf, branch-protection=none+pac-ret, branch-protection=. The source is primarily validating `dg-error` expectations emitted by the front end or option parser.

## Important APIs/Data Structures
Key functions or function families: __attribute__ Target attribute strings: branch-protection=leaf, branch-protection=none+pac-ret, branch-protection=

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are for=2.

## Dependencies
DejaGNU directives used: do, error Per-function target gating depends on `branch-protection=leaf, branch-protection=none+pac-ret, branch-protection=` strings being accepted by the AArch64 backend.

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
The test is sensitive to wording and line-number churn in diagnostics, so seemingly harmless message refactors can break it.

## Test/Build Signals
`dg-do`: "compile" `dg-error` expectations are present.
