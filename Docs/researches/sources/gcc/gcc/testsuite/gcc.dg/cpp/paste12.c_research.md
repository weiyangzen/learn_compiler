# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/paste12.c

## Purpose
Test correct diagnostics when pasting in #include. Source: PR preprocessor/6780.

## Important APIs/Data Structures
- Macro definitions under test: inc2, INC.
- Direct include/import surface: #include INC(stdio) /* { dg-error "pasting '<' and 'stdio' does not" } */.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Preprocessor flow enters referenced headers or companion sources in textual order, so include guards, `#import`, or `#pragma once` semantics directly shape the observed behavior.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -ftrack-macro-expansion=0.
- Textual dependencies referenced by this file: #include INC(stdio) /* { dg-error "pasting '<' and 'stdio' does not" } */.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- It also integrates with sibling fixtures through include/import edges, so changes to those companion files can change this test without editing the wrapper itself.
- Cross-directory include paths mean search-path configuration is part of the integration contract, especially for framework-style or shared common-test includes.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "pasting '<' and 'stdio' does not".

## Test/Build Signals
- File kind: .c translation unit; line count: 11.
- Harness mode: preprocess.
- Build flags: -ftrack-macro-expansion=0.
- Inline expected diagnostics: error=1.
- Direct include/import count: 1.
- Macro definitions present: 2.
