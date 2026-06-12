# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/syshdr2.h

## Purpose
This header is a GCC testsuite support fixture for system-header handling, warning suppression, and macro semantics across user versus system contexts. Its role is to inject macros, declarations, or header-context properties into sibling tests rather than provide standalone program logic. The leading comment states the motivating bug or scenario as `This file would generate an error because of #include_next, but the #pragma marks it a system header, so the error is suppressed.`. The interesting behavior is deferred until another translation unit includes this file.

## Important APIs/Data Structures
- The file intentionally minimizes API surface; the relevant structure is the single malformed construct, directive, or header context being presented to GCC.
- As a helper header, its effective API is inclusion itself: whichever translation unit imports it inherits the warning state or macro environment it establishes.

## Control Flow
The header has no standalone runtime flow; control is inherited from whichever testcase includes it. The source is effectively straight-line, which matches a reduced compiler reproducer more than an application routine. For non-run harness modes, the compiler phase outcome matters more than runtime branching.

## Dependencies
- Header dependencies: none; the testcase relies on builtin syntax, implicit testsuite conventions, or local declarations.
- Library-facing calls visible in the source: none beyond the startup/runtime environment implied by the harness.
- This header is coupled to sibling tests that include it; the include site determines whether its contents are treated as user or system-header material.

## Integration Points
The file integrates with GCC's `gcc.dg` harness through inline DejaGnu metadata, with `compile` selecting the primary phase under test. As a header fixture, its main integration point is inclusion by nearby testcase sources that expect the exact macro or warning context it establishes. The stable source path `sources/gcc/gcc/testsuite/gcc.dg/cpp/syshdr2.h` is itself a regression identifier used by GCC maintainers and bug references.

## Risks
Preprocessor regressions are often whitespace-, spelling-, or header-search-sensitive, so tiny lexer changes can invalidate the expected token stream.

## Test/Build Signals
Build/test signal summary: 5 source lines, 191 bytes, 0 directive categories, harness mode `compile`. As a header fixture, it has no standalone harness entry; its signal comes indirectly from the testcase sources that include it.
