# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/call-summaries-malloc.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`, `free`. It encodes expected analyzer knowledge with `__analyzer_eval` checkpoints.

## Important APIs/Data Structures
- Functions defined: `malloc_int(int i)`, `test_malloc_int(int x)`, `test_leak(int x)`, `wrapped_malloc(size_t sz)`, `wrapped_free(void *p)`, `test_wrapped_malloc_and_free(size_t sz)`, `test_use_after_free(void)`, `test_use_without_check(size_t sz)`.
- Key calls/builtins: `free`, `malloc`, `__analyzer_eval`, `__analyzer_dump_capacity`, `memset`.

## Control Flow
The executable surface is split across 9 function definition(s): `malloc_int`, `test_malloc_int`, `test_leak`, `wrapped_malloc`, `wrapped_free`, `test_wrapped_malloc_and_free`. Control flow is intentionally compact and diagnostic-driven, with 4 branches, 4 returns.

## Dependencies
- Includes: `<stdlib.h>`, `<string.h>`, `"../../gcc.dg/analyzer/analyzer-decls.h"`.
- External/compiler dependencies: analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Compiler option hooks: `-fanalyzer-call-summaries --param analyzer-min-snodes-for-call-summary=0`.
- Conditional integration: `"requires hosted libstdc++ for stdlib malloc" { ! hostedlib`.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- The test is coupled to exact diagnostic wording; changes near `TRUE` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 82; function definitions: 9; includes: 3.
- `dg-additional-options`: `-fanalyzer-call-summaries --param analyzer-min-snodes-for-call-summary=0`.
- `dg-skip-if`: `"requires hosted libstdc++ for stdlib malloc" { ! hostedlib`.
- Expected diagnostic directives: 6 warnings, 4 messages.
