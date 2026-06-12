# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/calloc-1.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`, `calloc`. It encodes expected analyzer knowledge with `__analyzer_eval` checkpoints. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `test_1(size_t sz)`.
- Key calls/builtins: `__analyzer_eval`, `calloc`, `__attribute__`, `__alloc_size__`, `__analyzer_dump_capacity`, `test_pr113333_1`, `test_pr113333_2`, `test_pr113333_3`.
- Important data structures/types: typedefs `size_t`.

## Control Flow
The executable surface is split across 1 function definition(s): `test_1`. Control flow is intentionally compact and diagnostic-driven, with 4 branches, 1 loops, 5 returns.

## Dependencies
- Includes: `"../../gcc.dg/analyzer/analyzer-decls.h"`.
- External/compiler dependencies: extern declarations `calloc`; analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.

## Risks
- The test is coupled to exact diagnostic wording; changes near `capacity: '\\(\[^\n\r\]*\\)3'` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 58; function definitions: 1; includes: 1.
- Expected diagnostic directives: 9 warnings, 1 bogus.
- Negative expectations: 1 `dg-bogus` guard(s), including `heap-based buffer over-read`.
