# Research: sources/gcc/gcc/testsuite/gcc.dg/nonnull-2.c

## Purpose
This file is a GCC testsuite testcase for nonnull diagnostics. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation.

## Important APIs/Data Structures
Referenced/declared APIs: `func1`, `func2`, `func3`, `func4`. Notable GCC-specific attributes: `nonnull`; `nonnull(2`; `nonnull (foo`; `nonnull(1`.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. The interesting path is the front-end acceptance/rejection path: the source is compiled specifically to elicit one diagnostic shape or one accepted construct.

## Dependencies
The file has no user-visible `#include` dependency, so it primarily depends on GCC builtins, predefined macros, or plain C syntax.

## Integration Points
It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression.

## Test/Build Signals
Primary harness mode: `compile`. Expected-result signal: `dg-warning` x3, `dg-error` x2.
