# Research: sources/gcc/gcc/testsuite/gcc.dg/noreturn-2.c

## Purpose
This file is a GCC testsuite testcase for type/attribute compatibility diagnostics. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Referenced/declared APIs: `abort`, `noreturn`. Notable GCC-specific attributes: `__noreturn__`.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. The interesting path is the front-end acceptance/rejection path: the source is compiled specifically to elicit one diagnostic shape or one accepted construct.

## Dependencies
The file has no user-visible `#include` dependency, so it primarily depends on GCC builtins, predefined macros, or plain C syntax. Harness-level dependencies come from `dg-options` ("-O3 -Wall").

## Integration Points
It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language. The runtime integration point is the process exit path: miscompilation converts directly into `abort`, which is the only observable API the harness needs.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression.

## Test/Build Signals
Primary harness mode: `compile`. Compiler flag signal: `"-O3 -Wall"`. Expected-result signal: `dg-bogus` x1. Runtime pass/fail signal is whether execution reaches the end without calling `abort`.
