# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/allocation-size-3.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`, `free`.

## Important APIs/Data Structures
- Functions defined: `test_1(void)`, `test_2(void)`, `test_3(int32_t n)`, `test_4(int32_t n, int32_t m)`.
- Key calls/builtins: `malloc`, `free`, `exit`.

## Control Flow
The executable surface is split across 4 function definition(s): `test_1`, `test_2`, `test_3`, `test_4`. Control flow is intentionally compact and diagnostic-driven, with 1 branches.

## Dependencies
- Includes: `<stdlib.h>`, `<stdio.h>`, `<stdint.h>`.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Compiler option hooks: `-fanalyzer-fine-grained`, `-Wno-analyzer-out-of-bounds`.
- Conditional integration: `"requires hosted libstdc++ for stdlib malloc" { ! hostedlib`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- The test is coupled to exact diagnostic wording; changes near `allocated buffer size is not a multiple of the pointee's size \\\[CWE-131\\\]` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 55; function definitions: 4; includes: 3.
- `dg-additional-options`: `-fanalyzer-fine-grained`, `-Wno-analyzer-out-of-bounds`.
- `dg-skip-if`: `"requires hosted libstdc++ for stdlib malloc" { ! hostedlib`.
- Expected diagnostic directives: 3 warnings, 9 messages.
