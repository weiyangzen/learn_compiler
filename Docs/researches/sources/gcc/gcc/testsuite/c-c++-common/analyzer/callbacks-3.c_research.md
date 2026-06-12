# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/callbacks-3.c

## Purpose
This file is an analyzer testcase for callback-driven control flow and state propagation. It attaches GCC attributes directly to declarations so the diagnostic engine inspects explicit metadata, not inferred behavior alone.

## Important APIs/Data Structures
- Functions defined: `test_1_callback(const void *p1, const void *p2)`, `test_1_caller(int *arr, size_t n)`.
- Key calls/builtins: `qsort`, `int`, `__attribute__`, `__nonnull__`, `__analyzer_dump_path`.
- Important data structures/types: typedefs `size_t`.

## Control Flow
The executable surface is split across 2 function definition(s): `test_1_callback`, `test_1_caller`. Control flow is intentionally compact and diagnostic-driven, with 1 returns.

## Dependencies
- Includes: `"analyzer-decls.h"`.
- External/compiler dependencies: extern declarations `qsort`; analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- The file depends on the analyzer declaration shim so multiple tests can share helper prototypes and builtin-like test intrinsics.

## Risks
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 19; function definitions: 2; includes: 1.
- Expected diagnostic directives: 1 messages.
