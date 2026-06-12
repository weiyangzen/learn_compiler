# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/missing-sysheader-MMD.c

## Purpose
Test that missing system headers are fatal errors with -MMD. PR 28435.

## Important APIs/Data Structures
- Direct include/import surface: #include <nonexistent.h>.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Preprocessor flow enters referenced headers or companion sources in textual order, so include guards, `#import`, or `#pragma once` semantics directly shape the observed behavior.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit message=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -MMD.
- Textual dependencies referenced by this file: #include <nonexistent.h>.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- It also integrates with sibling fixtures through include/import edges, so changes to those companion files can change this test without editing the wrapper itself.
- Cross-directory include paths mean search-path configuration is part of the integration contract, especially for framework-style or shared common-test includes.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as message: "nonexistent.h"; message: "terminated".
- Missing-header scenarios intentionally depend on fatal include resolution, so filesystem layout and dependency-file side effects are part of the regression surface.

## Test/Build Signals
- File kind: .c translation unit; line count: 10.
- Harness mode: compile.
- Build flags: -MMD.
- Inline expected diagnostics: message=2.
- Direct include/import count: 1.
