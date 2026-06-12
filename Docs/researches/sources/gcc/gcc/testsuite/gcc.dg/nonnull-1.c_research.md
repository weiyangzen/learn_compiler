# Research: sources/gcc/gcc/testsuite/gcc.dg/nonnull-1.c

## Purpose
This file is a GCC testsuite testcase for nonnull diagnostics. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Referenced/declared APIs: `func1`, `func2`, `__attribute__`, `func3`, `func4`. Notable GCC-specific attributes: `nonnull`; `nonnull(1`; `nonnull(1,3`; `nonnull(2`.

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
