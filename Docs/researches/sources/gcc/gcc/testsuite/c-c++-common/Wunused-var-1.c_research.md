# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-var-1.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It exercises the behavior through 20 small helper or test functions that isolate the trigger.

## Important APIs/Data Structures
- Functions defined: `f1(void)`, `f2(int x)`, `f3(int x)`, `f4(int x)`, `f5(int x)`, `f6(int x)`, `f7(int x, int *p)`, `f8(void)`.
- Key calls/builtins: `void`, `foo11`, `foo15`, `foo16`, `a`.
- Important data structures/types: structs `S`.

## Control Flow
The executable surface is split across 20 function definition(s): `f1`, `f2`, `f3`, `f4`, `f5`, `f6`. Control flow is intentionally compact and diagnostic-driven, with 7 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `foo11`, `foo15`, `foo16`.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wunused`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `set but not used` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 179; function definitions: 20; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wunused`.
- Expected diagnostic directives: 10 warnings.
