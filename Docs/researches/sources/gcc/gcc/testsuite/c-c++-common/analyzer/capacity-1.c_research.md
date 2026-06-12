# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/capacity-1.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`, `free`, `alloca`. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `test_1(void)`, `test_2(void)`, `test_3(void)`, `test_4(void)`, `test_5(void *p)`, `test_malloc(void)`, `test_alloca(size_t sz)`, `test_vla(size_t sz)`.
- Key calls/builtins: `__analyzer_dump_capacity`, `malloc`, `called_by_test_interproc_malloc`, `alloc_s`, `free`, `__builtin_alloca`.
- Important data structures/types: structs `s3`, `s`; typedefs `u32`.

## Control Flow
The executable surface is split across 13 function definition(s): `test_1`, `test_2`, `test_3`, `test_4`, `test_5`, `test_malloc`. Control flow is intentionally compact and diagnostic-driven, with 4 returns.

## Dependencies
- Includes: `<stdlib.h>`, `"../../gcc.dg/analyzer/analyzer-decls.h"`.
- External/compiler dependencies: compiler builtins such as `__builtin_*` intrinsics; analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Conditional integration: `"" { powerpc*-*-aix*`; `"requires hosted libstdc++ for stdlib malloc" { ! hostedlib`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `capacity: '\\(sizetype\\)16'` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 109; function definitions: 13; includes: 2.
- `dg-skip-if`: `"" { powerpc*-*-aix*`; `"requires hosted libstdc++ for stdlib malloc" { ! hostedlib`.
- Expected diagnostic directives: 11 warnings.
