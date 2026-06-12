# Research: sources/gcc/gcc/testsuite/gcc.dg/nonnull-7.c

## Purpose
This file is a GCC testsuite testcase for nonnull diagnostics. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Referenced/declared APIs: `__builtin_unreachable`. Builtin interfaces under test include `__builtin_unreachable`.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. The interesting path is the front-end acceptance/rejection path: the source is compiled specifically to elicit one diagnostic shape or one accepted construct.

## Dependencies
The file has no user-visible `#include` dependency, so it primarily depends on GCC builtins, predefined macros, or plain C syntax. Harness-level dependencies come from `dg-options` ("-O2 -Wsuggest-attribute=returns_nonnull"). The testcase also depends on GCC builtin expansion rather than only library calls, which makes it sensitive to front-end folding and middle-end canonicalization.

## Integration Points
It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression.

## Test/Build Signals
Primary harness mode: `compile { target nonpic`. Compiler flag signal: `"-O2 -Wsuggest-attribute=returns_nonnull"`. Expected-result signal: `dg-warning` x1.
