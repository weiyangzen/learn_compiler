# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/import1.c

## Purpose
This tests that our eagerness to apply the multiple include guard optimization to the #import doesn't stop us marking the file once-only. Neil Booth, 2 August 2003.

## Important APIs/Data Structures
- Macro definitions under test: BUG.
- Macro teardown or state mutation via: IMPORT1_H.
- Direct include/import surface: #include "import1.h"; #import "import1.h".

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Preprocessor flow enters referenced headers or companion sources in textual order, so include guards, `#import`, or `#pragma once` semantics directly shape the observed behavior.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -Wno-deprecated.
- Textual dependencies referenced by this file: #include "import1.h"; #import "import1.h".

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- It also integrates with sibling fixtures through include/import edges, so changes to those companion files can change this test without editing the wrapper itself.
- Use of `#import` ties the file to once-only include state inside libcpp, not just raw textual inclusion.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 16.
- Harness mode: preprocess.
- Build flags: -Wno-deprecated.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Direct include/import count: 2.
- Macro definitions present: 1.
