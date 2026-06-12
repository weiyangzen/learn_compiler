# Research: sources/gcc/gcc/testsuite/gcc.dg/completion-4.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `completion-4.c`. Its primary harness contract is compile { target { i?86-*-* x86_64-*-* under DejaGnu. Inline options further shape the scenario with --completion=-march=geo.

## Important APIs/data structures
- The file keeps its API surface intentionally minimal and relies mostly on inline directives and spelling-sensitive source constructs.

## Control flow
Control flow is shallow and the testcase mainly triggers compiler behavior through declarations, expressions, or directives. There is little statement-level flow beyond one-shot setup or direct validation.

## Dependencies
The file is largely self-contained and depends mainly on the GCC front end plus DejaGnu harness processing.

## Integration points
`dg-do` contributes compile { target { i?86-*-* x86_64-*-*. `dg-options` contributes --completion=-march=geo. The path `sources/gcc/gcc/testsuite/gcc.dg/completion-4.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
The main risk is narrow regression drift: small parser, optimizer, or harness changes can invalidate the historical expectation.

## Test/build signals
Build/test signal summary: 6 source lines, 193 bytes, 1 `dg-do` markers, 1 `dg-options` markers, directive-driven gcc.dg coverage.
