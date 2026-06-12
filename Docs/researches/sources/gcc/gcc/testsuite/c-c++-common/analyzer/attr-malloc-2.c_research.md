# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/attr-malloc-2.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`, `free`. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `test_1(const char *s)`, `test_2(const char *s)`, `test_3(const char *s)`.
- Key calls/builtins: `xstrdup`, `free`, `__attribute__`, `malloc`.

## Control Flow
The executable surface is split across 3 function definition(s): `test_1`, `test_2`, `test_3`. Control flow is intentionally compact and diagnostic-driven, with 1 returns.

## Dependencies
- Includes: none; the file is self-contained or relies on compiler builtins and explicit forward declarations.
- External/compiler dependencies: extern declarations `free`.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.

## Risks
- The test is coupled to exact diagnostic wording; changes near `leak of 'p'` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.

## Test/Build Signals
- Line count: 24; function definitions: 3; includes: 0.
- Expected diagnostic directives: 1 warnings, 1 messages, 1 bogus.
- Negative expectations: 1 `dg-bogus` guard(s), including `possibly-NULL`.
