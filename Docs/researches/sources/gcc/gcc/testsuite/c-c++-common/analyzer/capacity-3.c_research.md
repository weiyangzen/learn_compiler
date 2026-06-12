# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/capacity-3.c

## Purpose
This file is a static-analyzer memory/lifetime scenario built around allocation, deallocation, and object size reasoning. It models storage lifetime through `malloc`, `free`, `alloca`. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `__attribute__((noinline)) __analyzer_callee_1 (size_t inner_sz)`, `test_1(int flag, size_t outer_sz)`, `test_2(int flag, size_t sz)`, `test_3(size_t sz)`, `__attribute__((noinline)) __analyzer_callee_4 (size_t inner_sz)`, `test_4(int flag, size_t outer_sz)`.
- Key calls/builtins: `__analyzer_dump_capacity`, `__analyzer_dump_exploded_nodes`, `malloc`, `__analyzer_callee_1`, `free`, `__analyzer_callee_4`, `__builtin_alloca`.

## Control Flow
The executable surface is split across 6 function definition(s): `__attribute__`, `test_1`, `test_2`, `test_3`, `__attribute__`, `test_4`. Control flow is intentionally compact and diagnostic-driven, with 4 branches.

## Dependencies
- Includes: `<stdlib.h>`, `"analyzer-decls.h"`.
- External/compiler dependencies: compiler builtins such as `__builtin_*` intrinsics; analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Conditional integration: `"requires hosted libstdc++ for stdlib size_t" { ! hostedlib`.

## Risks
- The test is coupled to exact diagnostic wording; changes near `capacity: 'INIT_VAL\\(outer_sz_\[^\n\r\]*\\)'` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 84; function definitions: 6; includes: 2.
- `dg-skip-if`: `"requires hosted libstdc++ for stdlib size_t" { ! hostedlib`.
- Expected diagnostic directives: 12 warnings.
