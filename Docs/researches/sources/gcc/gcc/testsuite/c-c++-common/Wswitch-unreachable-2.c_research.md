# Research: sources/gcc/gcc/testsuite/c-c++-common/Wswitch-unreachable-2.c

## Purpose
This file is a front-end warning testcase for switch coverage, unreachable statements, or out-of-range case labels. It drives `switch` statements over small scalar domains.

## Important APIs/Data Structures
- Functions defined: `f(int i)`.
- Important data structures/types: this testcase stays minimal and uses only builtin scalar or pointer types.

## Control Flow
The executable surface is split across 1 function definition(s): `f`. Control flow is intentionally compact and diagnostic-driven, with 1 switches, 1 goto edges, 1 case labels, 2 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.

## Risks
- The main regression risk is silent broadening or narrowing of the warning heuristic that this minimal testcase isolates.

## Test/Build Signals
- Line count: 18; function definitions: 1; includes: 0.
- `dg-do`: `compile`.
- Expected diagnostic directives: 1 bogus.
- Negative expectations: 1 `dg-bogus` guard(s), including `statement will never be executed`.
