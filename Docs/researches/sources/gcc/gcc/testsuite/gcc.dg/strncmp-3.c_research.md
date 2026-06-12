# Research: sources/gcc/gcc/testsuite/gcc.dg/strncmp-3.c

## Purpose
This file is a GCC testsuite case for `strncmp-3.c` focused on builtin string operation expansion. It is exercised through the `gcc.dg` DejaGnu harness as a `run` testcase. It stresses builtin folding and inline expansion for libc-like string routines while preserving correct observable comparison or copy semantics. The visible callable surface centers on strncmp, __attribute__. Compilation is shaped by options such as -O2 -Wall.

## Important APIs/data structures
- Functions declared or defined in the file: strncmp, __attribute__.
- `extern` contracts relied on by the testcase: strncmp.
- Macro definitions that shape generated variants or assertions: AB_D, ABCDEF_H, ABCDEFGHIJKLMN_P, strncmp.
- File-scope objects or declaration anchors: AB_D, ABCDEF_H.
- GCC attributes under test: noipa.
- Builtin or TM-specific entry points referenced directly: __builtin_abort.

## Control flow
Control enters through strncmp, __attribute__ when the testcase needs executable code. Visible statement structure includes 2 `if`. Runtime checks collapse failure handling into `abort`, so any wrong fold or transformation becomes an immediate harness failure. Because this is a run testcase, successful compilation is not enough; the produced binary must preserve the encoded semantic checks.

## Dependencies
Preprocessor dependencies are encoded through local macros such as AB_D, ABCDEF_H, ABCDEFGHIJKLMN_P, strncmp. Attribute parsing and propagation matter through noipa. Builtin semantics are required for __builtin_abort. The testcase expects external definitions or ABI contracts for strncmp. Compiler pipeline dependencies are selected with options such as -O2 -Wall. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes run. `dg-options` contributes -O2 -Wall. The source path `sources/gcc/gcc/testsuite/gcc.dg/strncmp-3.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 57 source lines, 1525 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), macro fixture coverage, builtin or TM coverage, attribute coverage, builtin string operation expansion.
