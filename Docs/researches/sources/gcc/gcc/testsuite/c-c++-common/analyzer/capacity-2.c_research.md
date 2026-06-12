# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/capacity-2.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`, `realloc`.

## Important APIs/Data Structures
- Functions defined: `test_realloc_1(void *p, size_t new_sz)`, `test_realloc_2(size_t sz_a, size_t sz_b)`, `test_might_realloc(void)`, `test_cant_realloc(void)`.
- Key calls/builtins: `__analyzer_dump_capacity`, `malloc`, `might_realloc`, `cant_realloc`, `realloc`.

## Control Flow
The executable surface is split across 4 function definition(s): `test_realloc_1`, `test_realloc_2`, `test_might_realloc`, `test_cant_realloc`. Control flow is intentionally compact and diagnostic-driven, with 4 returns.

## Dependencies
- Includes: `<stdlib.h>`, `"analyzer-decls.h"`.
- External/compiler dependencies: extern declarations `might_realloc`, `cant_realloc`; analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Compiler option hooks: `-fno-exceptions`.
- Conditional integration: `"" { powerpc*-*-aix*`; `"requires hosted libstdc++ for stdlib size_t" { ! hostedlib`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- The test is coupled to exact diagnostic wording; changes near `capacity: 'UNKNOWN\\(sizetype\\)'` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 59; function definitions: 4; includes: 2.
- `dg-additional-options`: `-fno-exceptions`.
- `dg-skip-if`: `"" { powerpc*-*-aix*`; `"requires hosted libstdc++ for stdlib size_t" { ! hostedlib`.
- Expected diagnostic directives: 10 warnings.
