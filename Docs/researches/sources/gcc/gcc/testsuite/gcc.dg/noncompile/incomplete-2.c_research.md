# Research: sources/gcc/gcc/testsuite/gcc.dg/noncompile/incomplete-2.c

## Purpose
This file is a GCC testsuite testcase for negative parser/semantic diagnostics. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. Because it lives under `gcc.dg/noncompile`, the success condition is that GCC rejects the source in the intended way rather than accepting it. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Referenced/declared APIs: `g95_type_for_mode`. Named aggregate/type declarations: `enum machine_mode`.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. The interesting path is the front-end acceptance/rejection path: the source is compiled specifically to elicit one diagnostic shape or one accepted construct.

## Dependencies
The file has no user-visible `#include` dependency, so it primarily depends on GCC builtins, predefined macros, or plain C syntax. Harness-level dependencies come from `dg-options` ("-w").

## Integration Points
It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression. Negative tests risk accidental acceptance if parser recovery changes or if later diagnostics mask the intended primary error.

## Test/Build Signals
Primary harness mode is inferred as `compile` from the DejaGnu comments and file role. Compiler flag signal: `"-w"`. Expected-result signal: `dg-error` x1.
