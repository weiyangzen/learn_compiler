# Research: sources/gcc/gcc/testsuite/gcc.dg/complex-1.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `complex-1.c`. Its primary harness contract is run under DejaGnu. The visible executable or macro entry surface centers on abort, foo, __builtin_va_start, __builtin_va_arg, __builtin_va_end, bar, and 1 more. Inline options further shape the scenario with -O.

## Important APIs/data structures
- Function-like entry points or invoked helpers: abort, foo, __builtin_va_start, __builtin_va_arg, __builtin_va_end, bar, and 1 more.
- File-scope objects or declarative anchors: ap, cf, return.
- GCC builtins referenced: __builtin_va_list, __builtin_va_start, __builtin_va_arg, __builtin_va_end.

## Control flow
Interesting behavior is reached through abort, foo, __builtin_va_start, __builtin_va_arg, __builtin_va_end, bar, and 1 more. Visible control constructs include 1 `if`, 2 `return`.

## Dependencies
Builtin dependencies: __builtin_va_list, __builtin_va_start, __builtin_va_arg, __builtin_va_end.

## Integration points
`dg-do` contributes run. `dg-options` contributes -O. The path `sources/gcc/gcc/testsuite/gcc.dg/complex-1.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
Builtin folding or special semantic handling is central, so optimizer and constant-evaluation changes can alter expected behavior.

## Test/build signals
Build/test signal summary: 31 source lines, 652 bytes, 1 `dg-do` markers, 1 `dg-options` markers, builtin coverage, directive-driven gcc.dg coverage.
