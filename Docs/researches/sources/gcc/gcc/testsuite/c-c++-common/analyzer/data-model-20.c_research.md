# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/data-model-20.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`, `free`.

## Important APIs/Data Structures
- Functions defined: none; the file contributes declarations or header forwarding only.
- Key calls/builtins: `malloc`, `free`, `test`.
- Important data structures/types: structs `foo`.

## Control Flow
The file is declaration-only and has no executable function body. Control flow is intentionally compact and diagnostic-driven, with 2 branches, 2 loops, 3 returns.

## Dependencies
- Includes: `<stdlib.h>`.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Compiler option hooks: `-Wno-analyzer-too-complex`.
- Conditional integration: `"requires hosted libstdc++ for stdlib malloc" { ! hostedlib`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `infinite loop` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 30; function definitions: 0; includes: 1.
- `dg-additional-options`: `-Wno-analyzer-too-complex`.
- `dg-skip-if`: `"requires hosted libstdc++ for stdlib malloc" { ! hostedlib`.
- Expected diagnostic directives: 2 warnings, 1 bogus.
- Negative expectations: 1 `dg-bogus` guard(s), including `double-'free'`.
