# Research: sources/gcc/gcc/testsuite/gcc.dg/fixed-point/struct-layout-1.c

## Purpose
This testcase targets `struct-layout-1.c` under the `gcc.dg` harness. It belongs to the fixed-point GCC extension tests and exercises parser, semantic, folding, optimization, or runtime support for `_Fract`, `_Accum`, and `_Sat` constructs. This test is based on the test from ../dfp/. The primary harness action is run. It is further shaped by options such as -std=gnu99. The visible entry surface is centered on check_var, main, abort, va_start, va_arg, va_end.

## Important APIs/data structures
- Functions or macro-generated entry points: check_var, main, abort, va_start, va_arg, va_end.
- Structs declared locally: S1, S2, S3, S4, S5.

## Control flow
Execution or semantic triggering flows through check_var, main, abort, va_start, va_arg, va_end. Visible statement flow includes 5 `if`, 2 `return`.

## Dependencies
Direct includes: <stdarg.h>. Varargs coverage depends on the target ABI lowering for fixed-point arguments through `va_list`, `va_start`, and `va_arg`. Runtime tests use `abort` as the failure signal expected by the DejaGnu run harness. The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes run. `dg-options` contributes -std=gnu99. This source integrates with the fixed-point testsuite cluster by checking one narrow language or optimizer rule against many fixed-point spellings.

## Risks
Runtime assertions depend on target execution semantics, so backend lowering or constant-folding changes can surface as failures. Fixed-point behavior is target-sensitive and easy to perturb with parser, conversion, saturation, or optimizer rewrites.

## Test/build signals
Build/test signal summary: 77 source lines, 956 bytes, 1 `dg-do` markers, 1 `dg-options` markers, fixed-point language coverage.
