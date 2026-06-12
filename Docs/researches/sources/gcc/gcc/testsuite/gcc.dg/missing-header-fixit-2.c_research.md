# Research: sources/gcc/gcc/testsuite/gcc.dg/missing-header-fixit-2.c

## Purpose
This file is a GCC testsuite testcase for diagnostic fix-it generation. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
The important surface here is the raw language construct itself rather than a reusable API: the testcase is built around declarations, expressions, and harness directives.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. The interesting path is the front-end acceptance/rejection path: the source is compiled specifically to elicit one diagnostic shape or one accepted construct.

## Dependencies
Direct textual dependencies are `"missing-header-fixit-2.h"`. Harness-level dependencies come from `dg-options` ("-fpermissive -fdiagnostics-generate-patch").

## Integration Points
It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language. Quoted includes make the testcase span multiple listed source files, so header/source pairing is part of the contract.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression. Patch/fix-it tests are especially sensitive to absolute paths and patch hunk formatting, which are outside the core parser logic.

## Test/Build Signals
Primary harness mode is inferred as `compile` from the DejaGnu comments and file role. Compiler flag signal: `"-fpermissive -fdiagnostics-generate-patch"`. Expected-result signal: `dg-warning` x2, `dg-regexp` x2.
