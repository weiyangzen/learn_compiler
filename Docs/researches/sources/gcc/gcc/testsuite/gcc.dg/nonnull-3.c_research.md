# Research: sources/gcc/gcc/testsuite/gcc.dg/nonnull-3.c

## Purpose
This file is a GCC testsuite testcase for nonnull diagnostics. It validates compile-time behavior, either by expecting a diagnostic profile or by checking optimizer/backend artifacts after compilation. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Referenced/declared APIs: `__builtin_bzero`, `__builtin_bcopy`, `__builtin_bcmp`, `__builtin_index`, `__builtin_rindex`, `__builtin_memcpy`, `__builtin_memmove`, `__builtin_memcmp`, `__builtin_memset`, `__builtin_mempcpy`, .... Builtin interfaces under test include `__builtin_bcmp`, `__builtin_bcopy`, `__builtin_bzero`, `__builtin_fputc`, `__builtin_fputc_unlocked`, `__builtin_fputs`, `__builtin_fputs_unlocked`, `__builtin_fwrite`, `__builtin_fwrite_unlocked`, `__builtin_index`, ....

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. The interesting path is the front-end acceptance/rejection path: the source is compiled specifically to elicit one diagnostic shape or one accepted construct.

## Dependencies
Direct textual dependencies are `<stddef.h>`. Harness-level dependencies come from `dg-options` ("-Wnonnull"). The testcase also depends on GCC builtin expansion rather than only library calls, which makes it sensitive to front-end folding and middle-end canonicalization.

## Integration Points
It integrates with GCC diagnostics formatting and location reporting, not just acceptance of the source language.

## Risks
Diagnostic text matching is brittle: wording, caret placement, or line-number changes can break the test without a real semantic regression.

## Test/Build Signals
Primary harness mode: `compile`. Compiler flag signal: `"-Wnonnull"`. Expected-result signal: `dg-warning` x65.
