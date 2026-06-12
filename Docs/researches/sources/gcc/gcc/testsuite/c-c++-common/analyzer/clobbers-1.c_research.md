# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/clobbers-1.c

## Purpose
This file is a static-analyzer state-tracking scenario focused on aliasing and symbolic value precision. It encodes expected analyzer knowledge with `__analyzer_eval` checkpoints.

## Important APIs/Data Structures
- Functions defined: `test_1(void)`, `test_2(struct foo f)`, `test_3(struct foo *p)`, `test_4(struct coord *p)`, `test_5(struct s5 *p)`, `test_6(struct s6 *p, struct foo *q)`.
- Key calls/builtins: `__analyzer_eval`, `__analyzer_dump_exploded_nodes`.
- Important data structures/types: structs `foo`, `coord`, `s5`, `s6`.

## Control Flow
The executable surface is split across 6 function definition(s): `test_1`, `test_2`, `test_3`, `test_4`, `test_5`, `test_6`. Control flow is intentionally compact and diagnostic-driven, with 3 branches.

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
- Line count: 97; function definitions: 6; includes: 1.
- Expected diagnostic directives: 29 warnings.
