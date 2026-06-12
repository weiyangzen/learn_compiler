# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/include1.c

## Purpose
Tests that "#include MACRO" works. Source: Neil Booth, 29 Oct 2000.

## Important APIs/Data Structures
- Macro definitions under test: MACRO.
- Direct include/import surface: #include MACRO.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Preprocessor flow enters referenced headers or companion sources in textual order, so include guards, `#import`, or `#pragma once` semantics directly shape the observed behavior.
- Conditional compilation is central to the scenario, with directive counts: ifndef=1, endif=1.
- The file uses explicit `#error`/`#warning` directives to terminate or annotate selected branches, so those directives themselves are part of the intended control flow.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Textual dependencies referenced by this file: #include MACRO.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- It also integrates with sibling fixtures through include/import edges, so changes to those companion files can change this test without editing the wrapper itself.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 13.
- Harness mode: preprocess.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Direct include/import count: 1.
- Macro definitions present: 1.
