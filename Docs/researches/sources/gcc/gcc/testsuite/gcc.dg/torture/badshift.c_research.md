# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/badshift.c

## Purpose
This file is a GCC testsuite case for `badshift.c` focused on optimizer and code-generation torture coverage. It is exercised through the `gcc.dg` DejaGnu harness as a `run` testcase. Top-level source comments describe the intent as PR rtl-optimization/20532. It is part of the torture bucket, so the same source is intended to survive a wide optimization matrix rather than a single narrowly scripted pass. The visible callable surface centers on badshift, abort, main. Compilation is shaped by options such as -march=i386" { target { { i?86-*-* x86_64-*-*.

## Important APIs/data structures
- Functions declared or defined in the file: badshift, abort, main.
- `extern` contracts relied on by the testcase: abort.

## Control flow
Control enters through badshift, abort, main when the testcase needs executable code. Visible statement structure includes 1 `if`, 2 `return`. Runtime checks collapse failure handling into `abort`, so any wrong fold or transformation becomes an immediate harness failure. Because this is a run testcase, successful compilation is not enough; the produced binary must preserve the encoded semantic checks.

## Dependencies
The testcase expects external definitions or ABI contracts for abort. Compiler pipeline dependencies are selected with options such as -march=i386" { target { { i?86-*-* x86_64-*-*. The file depends on surviving many optimization levels and targets without relying on one narrow pass implementation.

## Integration points
`dg-do` contributes run. `dg-options` contributes -march=i386" { target { { i?86-*-* x86_64-*-*. The source path `sources/gcc/gcc/testsuite/gcc.dg/torture/badshift.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Torture cases risk latent UB assumptions being exposed differently across targets and optimization pipelines.

## Test/build signals
Build/test signal summary: 29 source lines, 606 bytes, 1 `dg-do` marker(s), 2 `dg-options` marker(s), optimizer and code-generation torture coverage.
