# Research: sources/gcc/gcc/testsuite/c-c++-common/Wtautological-compare-1.c

## Purpose
This file is a warning testcase for comparisons that are provably constant because of type ranges or folded predicates. It exercises the behavior through 4 small helper or test functions that isolate the trigger.

## Important APIs/Data Structures
- Functions defined: `fn1(int a, int *p)`, `fn2(int a)`, `fn3(int i, int j)`, `fn4(int x, int y)`.
- Macros: `X`, `Y`, `A`.

## Control Flow
The executable surface is split across 4 function definition(s): `fn1`, `fn2`, `fn3`, `fn4`. Control flow is intentionally compact and diagnostic-driven, with 36 branches, 1 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wtautological-compare`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `self-comparison always evaluates to false` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 70; function definitions: 4; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wtautological-compare`.
- Expected diagnostic directives: 15 warnings.
