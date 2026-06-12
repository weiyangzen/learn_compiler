# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-value-1.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It exercises the behavior through 1 small helper or test functions that isolate the trigger.

## Important APIs/Data Structures
- Functions defined: `foo(double _Complex x)`.
- Key calls/builtins: `f`.

## Control Flow
The executable surface is split across 1 function definition(s): `foo`. Control flow is intentionally compact and diagnostic-driven, with 1 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wunused-value`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `value computed is not used` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 33; function definitions: 1; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wunused-value`.
- Expected diagnostic directives: 7 warnings, 8 bogus.
- Negative expectations: 8 `dg-bogus` guard(s), including `value computed is not used`, `value computed is not used`, `value computed is not used`.
