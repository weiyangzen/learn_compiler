# Research: sources/gcc/gcc/testsuite/c-c++-common/Wswitch-unreachable-3.c

## Purpose
This file is a front-end warning testcase for switch coverage, unreachable statements, or out-of-range case labels. It drives `switch` statements over small scalar domains.

## Important APIs/Data Structures
- Functions defined: `g(int i)`.
- Key calls/builtins: `f`, `__builtin_memset`.

## Control Flow
The executable surface is split across 1 function definition(s): `g`. Control flow is intentionally compact and diagnostic-driven, with 2 switches.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `f`; compiler builtins such as `__builtin_*` intrinsics.

## Integration Points
- This source plugs into the shared `c-c++-common` DejaGNU suite and is compiled to validate front-end diagnostics rather than runtime output.

## Risks
- The test is coupled to exact diagnostic wording; changes near `statement will never be executed` can break the expectation even if the underlying warning remains semantically correct.

## Test/Build Signals
- Line count: 29; function definitions: 1; includes: 0.
- `dg-do`: `compile`.
- Expected diagnostic directives: 2 warnings.
