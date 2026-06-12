# Research: sources/gcc/gcc/testsuite/gcc.dg/memcpy-2.c

## Purpose
This file is a GCC testsuite testcase for builtin memory optimization. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Referenced/declared APIs: `__builtin_object_size`, `memcpy`. Named aggregate/type declarations: `struct S`. Notable GCC-specific attributes: `gnu_inline, always_inline, artificial`. Builtin interfaces under test include `__builtin___memcpy_chk`, `__builtin_object_size`.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. After parsing and optimization, the DejaGnu directives inspect GCC dumps or assembly output, so the effective control flow is compile pipeline driven rather than runtime driven.

## Dependencies
The file has no user-visible `#include` dependency, so it primarily depends on GCC builtins, predefined macros, or plain C syntax. Harness-level dependencies come from `dg-options` ("-O2 -fno-tree-dse"). The testcase also depends on GCC builtin expansion rather than only library calls, which makes it sensitive to front-end folding and middle-end canonicalization.

## Integration Points
It integrates with backend assembly emission through `scan-assembler` directives, tying the testcase to exact symbol or instruction patterns. It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression. Dump and assembly pattern checks are coupled to GCC internal naming and optimization shape, so refactors can require testcase maintenance.

## Test/Build Signals
Primary harness mode: `compile`. Compiler flag signal: `"-O2 -fno-tree-dse"`. Expected-result signal: `dg-final` x1, `dg-warning` x1.
