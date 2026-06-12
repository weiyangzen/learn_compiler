# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/computed-goto-1.c

## Purpose
This file is a static-analyzer state-tracking scenario focused on aliasing and symbolic value precision. It encodes expected analyzer knowledge with `__analyzer_eval` checkpoints.

## Important APIs/Data Structures
- Functions defined: `test_1(int pc)`, `test_duplicates(int pc)`, `test_multiple(int pc)`.
- Key calls/builtins: `__analyzer_dump_path`, `__analyzer_eval`.

## Control Flow
The executable surface is split across 3 function definition(s): `test_1`, `test_duplicates`, `test_multiple`. Control flow is intentionally compact and diagnostic-driven, with 5 goto edges, 4 returns.

## Dependencies
- Includes: `"../../gcc.dg/analyzer/analyzer-decls.h"`.
- External/compiler dependencies: analyzer helper intrinsics declared for the testsuite.

## Integration Points
- This source plugs into the shared `c-c++-common/analyzer` suite, so success depends on `-fanalyzer` producing the expected warning or note stream without crashing.
- Some directives are target-gated, so the file also serves as a portability check for architecture-, ABI-, or language-version-specific behavior.

## Risks
- The test is coupled to exact diagnostic wording; changes near `TRUE` can break the expectation even if the underlying warning remains semantically correct.
- Analyzer tests are path-sensitive; small CFG, inlining, or state-merge changes can legitimately move notes or alter whether a path remains explorable.
- Language mode, target gating, or hosted-library availability can hide failures on one configuration while exposing them on another.

## Test/Build Signals
- Line count: 61; function definitions: 3; includes: 1.
- Expected diagnostic directives: 6 warnings, 6 messages, 5 bogus.
- Negative expectations: 5 `dg-bogus` guard(s), including `UNKNOWN`, `UNKNOWN`, `UNKNOWN`.
