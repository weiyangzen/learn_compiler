# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/normalize-2.c

## Purpose
This file is a focused GCC preprocessor regression artifact whose meaning comes from its directives, tokens, and expected diagnostics.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit warning=15.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=c99 -Wnormalized=nfkc.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as warning: "not in NFKC"; warning: "not in NFC"; warning: "not in NFC"; warning: "not in NFC".

## Test/Build Signals
- File kind: .c translation unit; line count: 34.
- Harness mode: preprocess.
- Build flags: -std=c99 -Wnormalized=nfkc.
- Inline expected diagnostics: warning=15.
