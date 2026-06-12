# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-ucnid-1-utf8.c

## Purpose
Test C23 (= Unicode) rules for characters in identifiers.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit error=2, warning=2.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=c23 -pedantic-errors.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as error: "not in NFC"; error: "not in NFC"; warning: "not in NFC"; warning: "not in NFC".
- UTF-8 source encoding is part of the contract here; editors, locales, or checkout conversions that rewrite code points can invalidate the scenario.

## Test/Build Signals
- File kind: .c translation unit; line count: 13.
- Harness mode: preprocess.
- Build flags: -std=c23 -pedantic-errors.
- Inline expected diagnostics: error=2, warning=2.
