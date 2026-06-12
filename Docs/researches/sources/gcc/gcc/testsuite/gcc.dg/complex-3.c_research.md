# Research: sources/gcc/gcc/testsuite/gcc.dg/complex-3.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `complex-3.c`. Its primary harness contract is run under DejaGnu. The visible executable or macro entry surface centers on abort, exit, foo, __builtin_conjf, main. Inline options further shape the scenario with -O -fno-tree-sra.

## Important APIs/data structures
- Function-like entry points or invoked helpers: abort, exit, foo, __builtin_conjf, main.
- File-scope objects or declarative anchors: f, d.
- GCC builtins referenced: __builtin_conjf.

## Control flow
Interesting behavior is reached through abort, exit, foo, __builtin_conjf, main. Visible control constructs include 1 `if`, 1 `return`.

## Dependencies
Builtin dependencies: __builtin_conjf.

## Integration points
`dg-do` contributes run. `dg-options` contributes -O -fno-tree-sra. The path `sources/gcc/gcc/testsuite/gcc.dg/complex-3.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
Builtin folding or special semantic handling is central, so optimizer and constant-evaluation changes can alter expected behavior.

## Test/build signals
Build/test signal summary: 25 source lines, 513 bytes, 1 `dg-do` markers, 1 `dg-options` markers, builtin coverage, directive-driven gcc.dg coverage.
