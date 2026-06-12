# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/aliasing-3.c

## Purpose
This file is a static-analyzer state-tracking scenario focused on aliasing and symbolic value precision. It models storage lifetime through `malloc`, `__builtin_malloc`. It encodes expected analyzer knowledge with `__analyzer_eval` checkpoints.

## Important APIs/Data Structures
- Functions defined: `test_1(struct s1 **pp1, struct s1 *p1_parm)`, `test_2(struct s2 **pp2, struct s2 *p2_parm)`, `test_3(struct s3 **pp3, struct s3 *p3_parm)`.
- Key calls/builtins: `__analyzer_eval`, `__builtin_malloc`.
- Important data structures/types: structs `s1`, `s2`, `s3`.

## Control Flow
The executable surface is split across 3 function definition(s): `test_1`, `test_2`, `test_3`. Control flow is intentionally compact and diagnostic-driven, with 3 branches, 3 returns.

## Dependencies
- Includes: `"../../gcc.dg/analyzer/analyzer-decls.h"`.
- External/compiler dependencies: compiler builtins such as `__builtin_*` intrinsics; analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.

## Risks
- The test is coupled to exact diagnostic wording; changes near `TRUE` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 73; function definitions: 3; includes: 1.
- Expected diagnostic directives: 9 warnings.
