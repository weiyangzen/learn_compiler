# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/include4.c

## Purpose
Preprocessing tokens are always formed according to a greedy algorithm, so "#include <stddef.h" must be interpreted as a sequence of tokens, of which the "h" then gets macro expanded. Likewise the other examples.

## Important APIs/Data Structures
- Macro definitions under test: h, foo.
- Macro teardown or state mutation via: h.
- Direct include/import surface: #include <stddef.h; #include <foo; #include <foo /*.

## Control Flow
- The file carries no local `dg-do` directive, which usually means it is consumed as an include/import fixture by another test and its control flow is inherited from the parent translation unit.
- Preprocessor flow enters referenced headers or companion sources in textual order, so include guards, `#import`, or `#pragma once` semantics directly shape the observed behavior.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Textual dependencies referenced by this file: #include <stddef.h; #include <foo; #include <foo /*.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- It also integrates with sibling fixtures through include/import edges, so changes to those companion files can change this test without editing the wrapper itself.
- Cross-directory include paths mean search-path configuration is part of the integration contract, especially for framework-style or shared common-test includes.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 14.
- Harness mode: inherited/no local dg-do.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Direct include/import count: 3.
- Macro definitions present: 2.
