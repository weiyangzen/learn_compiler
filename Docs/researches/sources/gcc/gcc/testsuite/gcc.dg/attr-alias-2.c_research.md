# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alias-2.c

## Purpose
This link test validates ordinary aliasing to a static function and aliasing to a function that is also given an explicit assembler name. It ensures the alias attribute survives far enough to produce a linkable symbol mapping.

## Important APIs/Data Structures
- `Static implementation functions `f1` and `f2`.`
- `Alias declarations `g1` -> `f1` and `g2` -> asm-labeled symbol `a2`.`
- `Macros `STR/STR1/STR2` build the user-label-prefixed asm name.`

## Control Flow
The file defines `f1` and asm-named `f2`, declares aliases `g1` and `g2`, then calls both aliases from `main`. Successful link and execution mean the aliases resolved to the intended implementations.

## Dependencies
Target/runtime gating comes from `dg-require-alias "" `. Important harness options: `dg-options "-funit-at-a-time" `.

## Integration Points
It spans front-end attribute parsing, symbol table creation, user asm name handling, and final linker-visible symbol emission. The opening source comment frames the testcase as: PR 19031.

## Risks
Alias behavior is ABI-facing. Regressions can appear during symbol name mangling, asm-name handling, or link-time dead stripping.

## Test/Build Signals
The primary harness mode is `dg-do link `.
