# Research: sources/gcc/gcc/testsuite/gcc.dg/old-style-then-proto-1.c

## Purpose
This file is a GCC testsuite testcase for compile-time semantic or optimization regression coverage. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Defined entry points: `f1`, `f2`. Referenced/declared APIs: `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `f10`, `f11`, `f12`, ....

## Control Flow
The file centers on 2 defined function(s): `f1`, `f2`. The interesting path is the front-end acceptance/rejection path: the source is compiled specifically to elicit one diagnostic shape or one accepted construct.

## Dependencies
The file has no user-visible `#include` dependency, so it primarily depends on GCC builtins, predefined macros, or plain C syntax. Harness-level dependencies come from `dg-options` ("-std=gnu17").

## Integration Points
It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression.

## Test/Build Signals
Primary harness mode: `compile`. Compiler flag signal: `"-std=gnu17"`. Expected-result signal: `dg-warning` x4, `dg-error` x9, `dg-message` x9.
