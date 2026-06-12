# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/mi2c.h

## Purpose
This header is a GCC testsuite support fixture for traditional-cpp compatibility, old preprocessor directives, and legacy macro expansion behavior. Its role is to inject macros, declarations, or header-context properties into sibling tests rather than provide standalone program logic. The leading comment states the motivating bug or scenario as `Test for overly eager multiple include optimization. Problem distilled from glibc 2.0.7's time.h, sys/time.h, timebits.h. Problem noted by Tom Tromey <tromey@cygnus.com>.`. The interesting behavior is deferred until another translation unit includes this file.

## Important APIs/Data Structures
- Preprocessor helpers or probe macros: have_x, t_h.
- File-scope objects or sentinels: x, y.

## Control Flow
The header has no standalone runtime flow; control is inherited from whichever testcase includes it. Visible control constructs include 1 `for`. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- This header is coupled to sibling tests that include it; the include site determines whether its contents are treated as user or system-header material.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. As a header fixture, its main integration point is inclusion by nearby testcase sources that expect the exact macro or warning context it establishes. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/trad/mi2c.h` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 15 source lines, 317 bytes, 0 directive categories, harness mode `compile`. As a header fixture, it has no standalone harness entry; its signal comes indirectly from the testcase sources that include it.
