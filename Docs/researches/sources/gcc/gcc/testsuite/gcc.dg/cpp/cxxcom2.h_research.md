# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/cxxcom2.h

## Purpose
A system header may contain C++ comments irrespective of mode.

## Important APIs/Data Structures
- Pragmas consumed by the preprocessor: GCC system_header.

## Control Flow
- The file carries no local `dg-do` directive, which usually means it is consumed as an include/import fixture by another test and its control flow is inherited from the parent translation unit.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit bogus=1.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- System-header behavior is relevant, so the result depends on GCC honoring `#pragma GCC system_header` during diagnostic suppression or relaxation.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- Because it is a non-translation-unit fixture, its real integration point is the parent test that includes or imports it and observes the resulting token stream or diagnostics.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as bogus: "style comment".

## Test/Build Signals
- File kind: .h header; line count: 4.
- Harness mode: inherited/no local dg-do.
- Inline expected diagnostics: bogus=1.
