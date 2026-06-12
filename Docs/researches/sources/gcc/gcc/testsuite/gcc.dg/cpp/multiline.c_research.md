# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/multiline.c

## Purpose
Test that multi-line tokens are recognized by cpp0 as being multiline . Source: Neil Booth, 17 Dec 2000. Line 1 Line 2 Line 3 Line 4.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit warning=4.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -nostdinc -C.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as warning: "missing term"; warning: "missing term"; warning: "missing term"; warning: "missing term".

## Test/Build Signals
- File kind: .c translation unit; line count: 25.
- Harness mode: preprocess.
- Build flags: -nostdinc -C.
- Inline expected diagnostics: warning=4.
