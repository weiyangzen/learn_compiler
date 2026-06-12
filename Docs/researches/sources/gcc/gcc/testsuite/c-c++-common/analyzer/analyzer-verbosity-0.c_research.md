# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/analyzer-verbosity-0.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It drives `switch` statements over small scalar domains. It models storage lifetime through `free`.

## Important APIs/Data Structures
- Functions defined: `calls_free_1(void *ptr)`, `test_1(void *ptr, int a, int b)`, `calls_free_2(void *ptr)`, `test_2(void *ptr, int a, int b)`, `called_by_test_3(void)`, `test_3(void *ptr)`.
- Key calls/builtins: `free`.

## Control Flow
The executable surface is split across 6 function definition(s): `calls_free_1`, `test_1`, `calls_free_2`, `test_2`, `called_by_test_3`, `test_3`. Control flow is intentionally compact and diagnostic-driven, with 2 branches, 2 switches, 4 case labels.

## Dependencies
- Includes: `<stdlib.h>`.
- External/compiler dependencies: limited to the DejaGNU testsuite harness and the warning option named in the file directives.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Compiler option hooks: `-fdiagnostics-show-line-numbers -fdiagnostics-path-format=inline-events -fdiagnostics-show-caret -fanalyzer-verbosity=0`.
- Conditional integration: `"requires hosted libstdc++ for stdlib free" { ! hostedlib`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- The test is coupled to exact diagnostic wording; changes near `double-'free' of 'ptr'` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.
- The file checks caret layout or fix-it ranges, which makes it especially sensitive to diagnostic formatting refactors.

## Test/Build Signals
- Line count: 254; function definitions: 6; includes: 1.
- `dg-additional-options`: `-fdiagnostics-show-line-numbers -fdiagnostics-path-format=inline-events -fdiagnostics-show-caret -fanalyzer-verbosity=0`.
- `dg-skip-if`: `"requires hosted libstdc++ for stdlib free" { ! hostedlib`.
- Expected diagnostic directives: 3 warnings.
