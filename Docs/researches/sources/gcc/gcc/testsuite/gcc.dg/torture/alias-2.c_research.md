# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/alias-2.c

## Purpose
This file is a GCC testsuite case for `alias-2.c` focused on optimizer and code-generation torture coverage. It is exercised through the `gcc.dg` DejaGnu harness as a `run` testcase. It is part of the torture bucket, so the same source is intended to survive a wide optimization matrix rather than a single narrowly scripted pass. The visible callable surface centers on ar1, main.

## Important APIs/data structures
- Functions declared or defined in the file: ar1, main.
- Builtin or TM-specific entry points referenced directly: __builtin_abort.

## Control flow
Control enters through ar1, main when the testcase needs executable code. Visible statement structure includes 1 `if`, 2 `return`. Runtime checks collapse failure handling into `abort`, so any wrong fold or transformation becomes an immediate harness failure. Because this is a run testcase, successful compilation is not enough; the produced binary must preserve the encoded semantic checks.

## Dependencies
Builtin semantics are required for __builtin_abort. The file depends on surviving many optimization levels and targets without relying on one narrow pass implementation.

## Integration points
`dg-do` contributes run. The source path `sources/gcc/gcc/testsuite/gcc.dg/torture/alias-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Torture cases risk latent UB assumptions being exposed differently across targets and optimization pipelines.

## Test/build signals
Build/test signal summary: 17 source lines, 368 bytes, 1 `dg-do` marker(s), builtin or TM coverage, optimizer and code-generation torture coverage.
