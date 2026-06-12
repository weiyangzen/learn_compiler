# Research: sources/gcc/gcc/testsuite/gcc.dg/noncompile/old-style-parm-1.c

## Purpose
This file is a GCC testsuite testcase for negative parser/semantic diagnostics. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. Because it lives under `gcc.dg/noncompile`, the success condition is that GCC rejects the source in the intended way rather than accepting it. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
The important surface here is the raw language construct itself rather than a reusable API: the testcase is built around declarations, expressions, and harness directives.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. The interesting path is the front-end acceptance/rejection path: the source is compiled specifically to elicit one diagnostic shape or one accepted construct.

## Dependencies
The file has no user-visible `#include` dependency, so it primarily depends on GCC builtins, predefined macros, or plain C syntax. Harness-level dependencies come from `dg-options` ("-Wno-old-style-definition").

## Integration Points
It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression. Negative tests risk accidental acceptance if parser recovery changes or if later diagnostics mask the intended primary error.

## Test/Build Signals
Primary harness mode: `compile`. Compiler flag signal: `"-Wno-old-style-definition"`. Expected-result signal: `dg-error` x1.
