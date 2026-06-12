# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/branch-protection-option.c

## Purpose
This file is a branch protection / BTI regression test in GCC's AArch64 testsuite. It drives a `"compile"` test with compiler options "-mbranch-protection=leaf -mbranch-protection=none+pac-ret". The source is primarily validating `dg-error` expectations emitted by the front end or option parser.

## Important APIs/Data Structures
The file keeps its API surface intentionally minimal; the important interface is the dg harness contract expressed in comments and command-line options.

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe.

## Dependencies
DejaGNU directives used: do, error, options

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
The test is sensitive to wording and line-number churn in diagnostics, so seemingly harmless message refactors can break it.

## Test/Build Signals
`dg-do`: "compile" `dg-options`: "-mbranch-protection=leaf -mbranch-protection=none+pac-ret" `dg-error` expectations are present.
