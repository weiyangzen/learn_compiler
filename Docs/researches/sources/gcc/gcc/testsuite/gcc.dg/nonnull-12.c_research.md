# Research: sources/gcc/gcc/testsuite/gcc.dg/nonnull-12.c

## Purpose
This file is a GCC testsuite testcase for nonnull diagnostics. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Referenced/declared APIs: `__attribute__`, `func1`, `func2`, `func3`, `func4`. Named aggregate/type declarations: `enum E`. Notable GCC-specific attributes: `nonnull_if_nonzero (1, 3, 4), nonnull_if_nonzero (2, 3, 4`; `nonnull_if_nonzero (1, 3, 4`; `nonnull_if_nonzero (1, 4, 6), nonnull_if_nonzero (3, 2, 5`; `nonnull_if_nonzero (2, 1, 5`; `nonnull_if_nonzero (3, 4, 6`.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. The interesting path is the front-end acceptance/rejection path: the source is compiled specifically to elicit one diagnostic shape or one accepted construct.

## Dependencies
Direct textual dependencies are `<stddef.h>`. Harness-level dependencies come from `dg-options` ("-Wnonnull").

## Integration Points
It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression.

## Test/Build Signals
Primary harness mode: `compile`. Compiler flag signal: `"-Wnonnull"`. Expected-result signal: `dg-warning` x10.
