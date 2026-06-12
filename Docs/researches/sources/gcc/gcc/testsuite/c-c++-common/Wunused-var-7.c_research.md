# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-var-7.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It exercises the behavior through 3 small helper or test functions that isolate the trigger.

## Important APIs/Data Structures
- Functions defined: `foo(void)`, `bar(void)`, `baz(void)`.
- Important data structures/types: this testcase stays minimal and uses only builtin scalar or pointer types.

## Control Flow
The executable surface is split across 3 function definition(s): `foo`, `bar`, `baz`. Control flow is mostly linear; the testcase relies on declaration shape and single-path execution more than runtime behavior.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wunused`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `no effect` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 48; function definitions: 3; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wunused`.
- Expected diagnostic directives: 9 warnings.
