# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/empty-include.c

## Purpose
GCC 3.4 would attempt to open stdin as the included file (PR 17610), causing a sort of hang. We should get an error.

## Important APIs/Data Structures
- Direct include/import surface: #include "" /* { dg-error "10:empty" "error on empty filename in include" } */.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Preprocessor flow enters referenced headers or companion sources in textual order, so include guards, `#import`, or `#pragma once` semantics directly shape the observed behavior.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -fshow-column.
- Textual dependencies referenced by this file: #include "" /* { dg-error "10:empty" "error on empty filename in include" } */.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- It also integrates with sibling fixtures through include/import edges, so changes to those companion files can change this test without editing the wrapper itself.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "10:empty".

## Test/Build Signals
- File kind: .c translation unit; line count: 14.
- Harness mode: preprocess.
- Build flags: -fshow-column.
- Inline expected diagnostics: error=1.
- Direct include/import count: 1.
