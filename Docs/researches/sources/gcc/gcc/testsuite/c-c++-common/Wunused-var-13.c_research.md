# Research: sources/gcc/gcc/testsuite/c-c++-common/Wunused-var-13.c

## Purpose
This file is a warning testcase for unused declarations, parameters, values, typedefs, or locals. It exercises the behavior through 2 small helper or test functions that isolate the trigger.

## Important APIs/Data Structures
- Functions defined: `f1(int i)`, `f2(int i)`.
- Important data structures/types: this testcase stays minimal and uses only builtin scalar or pointer types.

## Control Flow
The executable surface is split across 2 function definition(s): `f1`, `f2`. Control flow is intentionally compact and diagnostic-driven, with 2 goto edges, 4 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-Wunused`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 28; function definitions: 2; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-Wunused`.
- Expected diagnostic directives: none explicit; the testcase is checking successful compilation or the absence of diagnostics via `dg-bogus`/option control.
