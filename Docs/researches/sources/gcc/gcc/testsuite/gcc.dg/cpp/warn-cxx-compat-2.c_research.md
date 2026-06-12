# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/warn-cxx-compat-2.c

## Purpose
This file is a GCC `gcc.dg` testcase for preprocessor diagnostics, warning policy, and standards-compatibility reporting. The primary harness mode is `preprocess`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: preprocess, dg-options: -std=gnu99 -fdiagnostics-show-option -Werror=c++-compat, dg-error: identifier 'not' is a special operator name in C\\+\\+ .-Werror=c\\+\\+-compat., dg-message: some warnings being treated as errors" "" {target "*-*-*.

## Important APIs/Data Structures
- Preprocessor helpers or probe macros: not.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Instead of ordinary statement flow, the file's behavior is dominated by macro substitution and directive ordering. The significant flow is token-by-token preprocessing: macro expansion order, spelling preservation, and directive evaluation are the real execution path.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: preprocess, dg-options: -std=gnu99 -fdiagnostics-show-option -Werror=c++-compat, dg-error: identifier 'not' is a special operator name in C\\+\\+ .-Werror=c\\+\\+-compat., dg-message: some warnings being treated as errors" "" {target "*-*-*.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `preprocess` selecting the primary phase under test. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/warn-cxx-compat-2.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Diagnostic tests are wording- and phase-sensitive; valid compiler improvements can still require testcase updates if the message text or emission location changes. Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 4 source lines, 296 bytes, 4 directive categories, harness mode `preprocess`. Expected diagnostics are embedded inline, so the compiler log is a first-class success signal.
