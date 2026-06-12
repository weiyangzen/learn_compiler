# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/argcount.c

## Purpose
This file is a GCC `gcc.dg` testcase for traditional-cpp compatibility, old preprocessor directives, and legacy macro expansion behavior. The primary harness mode is `preprocess`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Test that we correctly complain about an invalid number of macro arguments.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: preprocess, dg-error: -:passed 2" "2 args to 1 param macro, -:passed 1" "1 arg to 0 param macro, -:passed 2" "2 args to 0 param macro, -:requires 2" "0 args to 2 param macro, -:requires 2" "1 args to 2 param macro, -:passed 3" "3 args to 2 param macro.

## Important APIs/Data Structures
- Declared helper or external entry points: f, h, g.
- Preprocessor helpers or probe macros: f, g, h.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Instead of ordinary statement flow, the file's behavior is dominated by macro substitution and directive ordering. The significant flow is token-by-token preprocessing: macro expansion order, spelling preservation, and directive evaluation are the real execution path.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: preprocess, dg-error: -:passed 2" "2 args to 1 param macro, -:passed 1" "1 arg to 0 param macro, -:passed 2" "2 args to 0 param macro, -:requires 2" "0 args to 2 param macro, -:requires 2" "1 args to 2 param macro, -:passed 3" "3 args to 2 param macro.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `preprocess` selecting the primary phase under test. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/argcount.c` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Diagnostic tests are wording- and phase-sensitive; valid compiler improvements can still require testcase updates if the message text or emission location changes. Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 21 source lines, 953 bytes, 2 directive categories, harness mode `preprocess`. Expected diagnostics are embedded inline, so the compiler log is a first-class success signal.
