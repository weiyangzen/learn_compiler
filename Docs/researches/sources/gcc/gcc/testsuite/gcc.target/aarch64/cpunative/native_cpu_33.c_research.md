# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/cpunative/native_cpu_33.c

## Purpose
This file is a native CPU detection test in GCC's AArch64 testsuite. It drives a `link { target { { aarch64*-*-linux*` test with additional options "-mcpu=native -mfix-cortex-a53-843419 -###"; compiler environment overrides GCC_CPUINFO=$srcdir/gcc.target/aarch64/cpunative/info_33. The source is primarily validating `dg-message` expectations emitted by the front end or option parser.

## Important APIs/Data Structures
Key functions or function families: main

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are return=1.

## Dependencies
Harness-set environment: GCC_CPUINFO -> $srcdir/gcc.target/aarch64/cpunative/info_33 DejaGNU directives used: additional-options, do, excess-errors, message, set-compiler-env-var

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
The test is sensitive to wording and line-number churn in diagnostics, so seemingly harmless message refactors can break it. Native-CPU tests depend on harness configuration and sanitized procinfo input, so portability across hosts is intentionally constrained.

## Test/Build Signals
`dg-do`: link { target { { aarch64*-*-linux* `dg-additional-options`: "-mcpu=native -mfix-cortex-a53-843419 -###" `dg-message` expectations are present. `dg-excess-errors` expectations are present. Environment shaping: GCC_CPUINFO=$srcdir/gcc.target/aarch64/cpunative/info_33.
