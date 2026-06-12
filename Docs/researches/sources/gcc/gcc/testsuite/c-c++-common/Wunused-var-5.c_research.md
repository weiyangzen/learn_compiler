# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-var-5.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It exercises the behavior through 4 small helper or test functions that isolate the trigger.

## Important APIs/Data Structures
- Functions defined: `f1(void)`, `f2(void)`, `f3(void)`, `f4(void)`.
- Important data structures/types: this testcase stays minimal and uses only builtin scalar or pointer types.

## Control Flow
The executable surface is split across 4 function definition(s): `f1`, `f2`, `f3`, `f4`. Control flow is intentionally compact and diagnostic-driven, with 1 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `extvari`, `extvarj`, `extvark`.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wunused`.

## Risks
- The main regression risk is silent broadening or narrowing of the warning heuristic that this minimal testcase isolates.

## Test/Build Signals
- Line count: 33; function definitions: 4; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wunused`.
- Expected diagnostic directives: none explicit; the testcase is checking successful compilation or the absence of diagnostics via `dg-bogus`/option control.
