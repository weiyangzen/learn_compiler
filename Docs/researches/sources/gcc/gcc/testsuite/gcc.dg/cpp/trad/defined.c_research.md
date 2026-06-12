# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/defined.c

## Purpose
This file is a GCC `gcc.dg` testcase for traditional-cpp compatibility, old preprocessor directives, and legacy macro expansion behavior. The primary harness mode is `preprocess`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Copyright (C) 2000 Free Software Foundation, Inc.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: preprocess, dg-error: -:defined.

## Important APIs/Data Structures
- Preprocessor helpers or probe macros: REGPARMS, defined, is_Z_defined, Z.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 12 `if` occurrences. The significant flow is token-by-token preprocessing: macro expansion order, spelling preservation, and directive evaluation are the real execution path.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: preprocess, dg-error: -:defined.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `preprocess` selecting the primary phase under test. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/defined.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Diagnostic tests are wording- and phase-sensitive; valid compiler improvements can still require testcase updates if the message text or emission location changes. Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 78 source lines, 1581 bytes, 2 directive categories, harness mode `preprocess`. Expected diagnostics are embedded inline, so the compiler log is a first-class success signal.
