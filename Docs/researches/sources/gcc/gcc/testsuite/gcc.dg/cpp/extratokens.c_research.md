# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/extratokens.c

## Purpose
Tests all directives that do not permit excess tokens at the end of the line. Source: Neil Booth, 4 Dec 2000. The combination of separate test cases.

## Important APIs/Data Structures
- Macro teardown or state mutation via: foo.
- Direct include/import surface: #include "mi1c.h" bar /* { dg-warning "extra tokens" "tokens after #include" } */.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Preprocessor flow enters referenced headers or companion sources in textual order, so include guards, `#import`, or `#pragma once` semantics directly shape the observed behavior.
- Conditional compilation is central to the scenario, with directive counts: if=2, ifdef=2, ifndef=1, else=1, endif=5.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit warning=9, bogus=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -Wno-deprecated.
- Textual dependencies referenced by this file: #include "mi1c.h" bar /* { dg-warning "extra tokens" "tokens after #include" } */.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- It also integrates with sibling fixtures through include/import edges, so changes to those companion files can change this test without editing the wrapper itself.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as warning: "extra tokens"; warning: "extra tokens"; warning: "extra tokens"; warning: "extra tokens".

## Test/Build Signals
- File kind: .c translation unit; line count: 38.
- Harness mode: preprocess.
- Build flags: -Wno-deprecated.
- Inline expected diagnostics: warning=9, bogus=1.
- Direct include/import count: 1.
