# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/call-summaries-3.c

## Purpose
This file is a static-analyzer state-tracking scenario focused on aliasing and symbolic value precision. It encodes expected analyzer knowledge with `__analyzer_eval` checkpoints.

## Important APIs/Data Structures
- Functions defined: `two_outcomes(int flag, int x, int y)`, `test_two_outcomes(int outer_flag, int a, int b)`.
- Key calls/builtins: `__analyzer_eval`.

## Control Flow
The executable surface is split across 2 function definition(s): `two_outcomes`, `test_two_outcomes`. Control flow is intentionally compact and diagnostic-driven, with 2 branches, 2 returns.

## Dependencies
- Includes: `"analyzer-decls.h"`.
- External/compiler dependencies: analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Compiler option hooks: `-fanalyzer-call-summaries --param analyzer-min-snodes-for-call-summary=0 -fno-analyzer-state-merge`.
- The file depends on the analyzer declaration shim so multiple tests can share helper prototypes and builtin-like test intrinsics.

## Risks
- The test is coupled to exact diagnostic wording; changes near `TRUE` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 29; function definitions: 2; includes: 1.
- `dg-additional-options`: `-fanalyzer-call-summaries --param analyzer-min-snodes-for-call-summary=0 -fno-analyzer-state-merge`.
- Expected diagnostic directives: 4 warnings.
