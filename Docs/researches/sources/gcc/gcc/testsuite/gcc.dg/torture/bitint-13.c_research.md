# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-13.c

## Purpose
This file is a GCC testsuite case for `bitint-13.c` focused on optimizer and code-generation torture coverage. It is exercised through the `gcc.dg` DejaGnu harness as a `run { target { bitint && int32plus` testcase. Top-level source comments describe the intent as PR c/102989. It is part of the torture bucket, so the same source is intended to survive a wide optimization matrix rather than a single narrowly scripted pass. Compilation is shaped by options such as -std=gnu23.

## Important APIs/data structures
- Macro definitions that shape generated variants or assertions: int128_val, int128_bitfld, int128, shrt_val, int_val, llong_val.
- Struct types exposed to parsing or optimization: S.
- GCC attributes under test: noipa.
- Builtin or TM-specific entry points referenced directly: __builtin_abort.

## Control flow
There is little or no executable surface; the testcase mainly exercises parsing, declaration handling, or post-compile artifact checks. Visible statement structure includes 10 `if`. Runtime checks collapse failure handling into `abort`, so any wrong fold or transformation becomes an immediate harness failure. Because this is a run testcase, successful compilation is not enough; the produced binary must preserve the encoded semantic checks.

## Dependencies
Preprocessor dependencies are encoded through local macros such as int128_val, int128_bitfld, int128, shrt_val, int_val, llong_val. Attribute parsing and propagation matter through noipa. Builtin semantics are required for __builtin_abort. Compiler pipeline dependencies are selected with options such as -std=gnu23. The file depends on surviving many optimization levels and targets without relying on one narrow pass implementation.

## Integration points
`dg-do` contributes run { target { bitint && int32plus. `dg-options` contributes -std=gnu23. `dg-skip-if` appears 2 time(s) to gate targets or verify the final artifact. The source path `sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-13.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Target gating indicates environment or architecture sensitivity. Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. Torture cases risk latent UB assumptions being exposed differently across targets and optimization pipelines.

## Test/build signals
Build/test signal summary: 171 source lines, 9871 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-skip-if` marker(s), macro fixture coverage, builtin or TM coverage, attribute coverage, optimizer and code-generation torture coverage.
