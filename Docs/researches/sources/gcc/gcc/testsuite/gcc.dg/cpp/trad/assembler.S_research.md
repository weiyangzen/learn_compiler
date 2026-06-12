# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/assembler.S

## Purpose
This file is a GCC `gcc.dg` testcase for traditional-cpp compatibility, old preprocessor directives, and legacy macro expansion behavior. The primary harness mode is `preprocess`, so success is defined by translation, preprocessing, linking, or expected diagnostics under the DejaGnu harness. The leading comment states the motivating bug or scenario as `Check we don't EOF on an unknown directive.`. The testcase is mostly declaration- or macro-driven, so the important behavior happens before ordinary runtime control flow exists. DejaGnu metadata narrows the contract with dg-do: preprocess, dg-final: { if ![file exists 20000510-1.i] { return, { set tmp [grep 20000510-1.i # line], { if {[string length $tmp] > 0, { pass "20000510-1.S: # preservation, { \, { fail "20000510-1.S: # preservation, dg-error: diagnostic.

## Important APIs/Data Structures
- Preprocessor helpers or probe macros: foo.

## Control Flow
Control flow is intentionally minimal because the testcase is driven by preprocessing, declaration parsing, or expected diagnostics. Visible control constructs include 2 `if` occurrences, 1 `return`. The significant flow is token-by-token preprocessing: macro expansion order, spelling preservation, and directive evaluation are the real execution path.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- Harness dependencies from directives: dg-do: preprocess, dg-final: { if ![file exists 20000510-1.i] { return, { set tmp [grep 20000510-1.i # line], { if {[string length $tmp] > 0, { pass "20000510-1.S: # preservation, { \, { fail "20000510-1.S: # preservation, dg-error: diagnostic.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `preprocess` selecting the primary phase under test. `dg-final` checks tie the testcase to assembler, RTL-dump, or emitted debug-record text, so output shape is part of the contract rather than just successful compilation. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/assembler.S` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Diagnostic tests are wording- and phase-sensitive; valid compiler improvements can still require testcase updates if the message text or emission location changes. Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 29 source lines, 894 bytes, 3 directive categories, harness mode `preprocess`. Post-build scan directives mean emitted assembler, debug records, or dump files are part of the oracle. Expected diagnostics are embedded inline, so the compiler log is a first-class success signal.
