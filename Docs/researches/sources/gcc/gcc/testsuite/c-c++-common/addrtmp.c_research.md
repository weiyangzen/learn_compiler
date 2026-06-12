# Research: sources/gcc/gcc/testsuite/c-c++-common/addrtmp.c

## Purpose
This file is a front-end regression testcase for address-taking of temporaries and diagnostic stability. It exercises the behavior through 6 small helper or test functions that isolate the trigger.

## Important APIs/Data Structures
- Functions defined: `g(int*x)`, `f1(void)`, `f2(int n)`, `h(void)`, `j(int n)`, `s(void)`.
- Important data structures/types: structs `A`; typedefs `b`.

## Control Flow
The executable surface is split across 6 function definition(s): `g`, `f1`, `f2`, `h`, `j`, `s`. Control flow is intentionally compact and diagnostic-driven, with 2 branches, 6 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-O2`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `returns address of local variable` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 30; function definitions: 6; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-O2`.
- Expected diagnostic directives: 3 warnings.
