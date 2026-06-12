# Research: sources/gcc/gcc/testsuite/c-c++-common/alias-1.c

## Purpose
This file is a regression testcase around alias-related attributes or declarations in common C/C++ warning code. It exercises the behavior through 3 small helper or test functions that isolate the trigger.

## Important APIs/Data Structures
- Functions defined: `f(int i)`, `g(int i)`, `h(int i)`.
- Important data structures/types: this testcase stays minimal and uses only builtin scalar or pointer types.

## Control Flow
The executable surface is split across 3 function definition(s): `f`, `g`, `h`. Control flow is intentionally compact and diagnostic-driven, with 3 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.
- Compiler option hooks: `-O2 -Wall`, `-std=c++20`, `-std=c23`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 23; function definitions: 3; includes: 0.
- `dg-do`: `compile`.
- `dg-options`: `-O2 -Wall`.
- `dg-additional-options`: `-std=c++20`, `-std=c23`.
- Expected diagnostic directives: none explicit; the testcase is checking successful compilation or the absence of diagnostics via `dg-bogus`/option control.
