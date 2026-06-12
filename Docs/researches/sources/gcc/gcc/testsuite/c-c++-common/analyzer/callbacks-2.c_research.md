# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/callbacks-2.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `free`.

## Important APIs/Data Structures
- Functions defined: `callback_1(void *p)`.
- Key calls/builtins: `free`, `void`.
- Important data structures/types: structs `ops`.

## Control Flow
The executable surface is split across 1 function definition(s): `callback_1`. Control flow is mostly linear; the testcase relies on declaration shape and single-path execution more than runtime behavior.

## Dependencies
- Includes: `<stdlib.h>`.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Conditional integration: `"requires hosted libstdc++ for stdlib free" { ! hostedlib`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `double-'free' of 'p'` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 24; function definitions: 1; includes: 1.
- `dg-skip-if`: `"requires hosted libstdc++ for stdlib free" { ! hostedlib`.
- Expected diagnostic directives: 1 warnings.
