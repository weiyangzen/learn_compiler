# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-parm-6.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It exercises the behavior through 2 small helper or test functions that isolate the trigger.

## Important APIs/Data Structures
- Functions defined: `foo(int a, int b, int c, int d, int e, int f, int g, int h, int i, int j, int k, int l, int m)`, `bar(int a, int b, int c, int d, int e, int f, int g, int h, int i, int j, int k, int l, int m, int n)`.
- Key calls/builtins: `baz`.

## Control Flow
The executable surface is split across 2 function definition(s): `foo`, `bar`. Control flow is intentionally compact and diagnostic-driven, with 1 loops, 1 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-O2 -Wunused-but-set-parameter=0`.

## Risks
- The main regression risk is silent broadening or narrowing of the warning heuristic that this minimal testcase isolates.

## Test/Build Signals
- Line count: 50; function definitions: 2; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-O2 -Wunused-but-set-parameter=0`.
- Expected diagnostic directives: none explicit; the testcase is checking successful compilation or the absence of diagnostics via `dg-bogus`/option control.
