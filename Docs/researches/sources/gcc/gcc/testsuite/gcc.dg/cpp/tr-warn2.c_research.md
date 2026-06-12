# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/tr-warn2.c

## Purpose
This file is a GCC `gcc.dg` testcase for trigraph translation, token pasting, and preprocessor warning behavior. The primary harness mode is `preprocess`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `K+R rejects use of function-like macros in non-function context. ANSI C explicitly permits this (the macro is not expanded). We should not warn about this during pre-expansion of arguments, since traditional preprocessors don't do pre-expansion, and we get the warning anyway during the re-scan pass if and only if it is appropriate.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: preprocess, dg-options: -Wtraditional, dg-warning: must be used with arguments.

## Important APIs/Data Structures
- Preprocessor helpers or probe macros: f, g, h.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 2 `if` occurrences. The significant flow is token-by-token preprocessing: macro expansion order, spelling preservation, and directive evaluation are the real execution path.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: preprocess, dg-options: -Wtraditional, dg-warning: must be used with arguments.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `preprocess` selecting the primary phase under test. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/tr-warn2.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Diagnostic tests are wording- and phase-sensitive; valid compiler improvements can still require testcase updates if the message text or emission location changes. Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 18 source lines, 723 bytes, 3 directive categories, harness mode `preprocess`. Expected diagnostics are embedded inline, so the compiler log is a first-class success signal.
