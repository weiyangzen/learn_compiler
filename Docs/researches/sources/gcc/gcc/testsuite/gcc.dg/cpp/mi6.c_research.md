# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/mi6.c

## Purpose
Another test case for over-eager multiple include optimization, where the leading "#if !defined" expression is obtained partially, or wholly, from macros. Neil Booth, 30 Sep 2001.

## Important APIs/Data Structures
- Macro definitions under test: EMPTYL, EMPTYR, NOT, DEFINED, NOT_DEFINED, guard, VAR.
- Macro teardown or state mutation via: EMPTYL, EMPTYR, NOT, DEFINED, NOT_DEFINED.
- Function-level anchors used to force parsing or warnings: abort, main.
- Direct include/import surface: #include "mi6a.h"; #include "mi6b.h"; #include "mi6c.h"; #include "mi6d.h"; #include "mi6e.h".

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Preprocessor flow enters referenced headers or companion sources in textual order, so include guards, `#import`, or `#pragma once` semantics directly shape the observed behavior.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: .
- Textual dependencies referenced by this file: #include "mi6a.h"; #include "mi6b.h"; #include "mi6c.h"; #include "mi6d.h"; #include "mi6e.h".

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- It also integrates with sibling fixtures through include/import edges, so changes to those companion files can change this test without editing the wrapper itself.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 61.
- Harness mode: compile.
- Build flags: .
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Direct include/import count: 5.
- Macro definitions present: 7.
