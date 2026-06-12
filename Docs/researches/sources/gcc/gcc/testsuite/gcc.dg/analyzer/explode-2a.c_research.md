# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/explode-2a.c

## Purpose
This file is a GCC analyzer testsuite input focused on state-explosion behavior, complexity limits, and the analyzer’s ability to keep reporting under combinatorial control flow. It encodes the scenario through `test`. The expected signal is expressed through diagnostics such as `"infinite loop"`; `"leak"`; `"leak"`; `"leak"`; `"leak"`.

## Important APIs/Data Structures
Defined functions: `test`. Notable called APIs/builtins: `get`, `malloc`, `free`.

## Control Flow
One defined entry point (`test`) carries the entire scenario. Control flow uses 1 `switch` construct, 1 `while` construct to force distinct analyzer states. Resource-release calls are intentionally placed on only some paths so the analyzer must distinguish safe and leaking executions.

## Dependencies
Includes: `stdlib.h`. Build behavior depends on explicit options: `"--param analyzer-max-enodes-per-program-point=200 --param analyzer-supernode-explosion-factor=50"`.

## Integration Points
DejaGnu expectations are attached inline through `dg-warning` directives.

## Risks
Primary regression risk is loss of precision around double free/close, infinite-loop / complexity, which would show up as missing warnings, changed note paths, or new false positives. Library summary drift would directly affect the expected analyzer state transitions.

## Test/Build Signals
dg-additional-options: `"--param analyzer-max-enodes-per-program-point=200 --param analyzer-supernode-explosion-factor=50"`. dg-warning: `"infinite loop"`; `"leak"`; `"leak"`; `"leak"`; `"leak"`.
