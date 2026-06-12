# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/atomic-builtins-pr114286.c

## Purpose
This file is a static-analyzer state-tracking scenario focused on aliasing and symbolic value precision. It encodes expected analyzer knowledge with `__analyzer_eval` checkpoints.

## Important APIs/Data Structures
- Functions defined: `test_atomic_load(void)`, `test_atomic_store(struct S x)`, `test_atomic_exchange(struct S x)`, `test_atomic_compare_exchange(struct S *e, struct S *d)`.
- Key calls/builtins: `__analyzer_eval`, `__atomic_load`, `__atomic_store`, `__atomic_exchange`, `__atomic_compare_exchange`.
- Important data structures/types: structs `S`.

## Control Flow
The executable surface is split across 4 function definition(s): `test_atomic_load`, `test_atomic_store`, `test_atomic_exchange`, `test_atomic_compare_exchange`. Control flow is intentionally compact and diagnostic-driven, with 3 returns.

## Dependencies
- Includes: `"analyzer-decls.h"`.
- External/compiler dependencies: analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- The file depends on the analyzer declaration shim so multiple tests can share helper prototypes and builtin-like test intrinsics.

## Risks
- The test is coupled to exact diagnostic wording; changes near `TRUE` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 48; function definitions: 4; includes: 1.
- Expected diagnostic directives: 8 warnings.
