# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/deref-before-check-2.c

## Purpose
This file is an analyzer null-dereference sequencing testcase that checks warnings after a prior dereference. It models storage lifetime through `free`, `__builtin_free`.

## Important APIs/Data Structures
- Functions defined: `test_1(struct st *p)`, `test_2(int flag_a, int flag_b, struct st *p)`, `test_3(struct st *a, struct st *b)`, `test_4(struct st *p)`, `test_check_after_strlen(const char *str)`, `test_6(struct st *a, struct st *b)`, `test_check_after_strcmp(const char *s1, const char *s2)`, `test_more_than_one_deref(struct st *p)`.
- Key calls/builtins: `__builtin_strlen`, `__builtin_memcpy`, `__builtin_free`, `printf`, `fprintf`, `__builtin_strcmp`.
- Important data structures/types: structs `st`.

## Control Flow
The executable surface is split across 12 function definition(s): `test_1`, `test_2`, `test_3`, `test_4`, `test_check_after_strlen`, `test_6`. Control flow is intentionally compact and diagnostic-driven, with 15 branches, 16 returns.

## Dependencies
- Includes: `<stdio.h>`.
- External/compiler dependencies: compiler builtins such as `__builtin_*` intrinsics.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.

## Risks
- The test is coupled to exact diagnostic wording; changes near `check of 'p' for NULL after already dereferencing it` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 130; function definitions: 12; includes: 1.
- Expected diagnostic directives: 9 warnings, 9 messages, 1 bogus.
- Negative expectations: 1 `dg-bogus` guard(s), including `double-'free'`.
