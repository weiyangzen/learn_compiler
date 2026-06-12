# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/macro10.c

## Purpose
Source: Neil Booth, 23 Sep 2001. A tricky, pathological corner case we used to get wrong. Expansion should go as follows. The asterisk indicates the token has "blue paint" can no longer be macro expanded. We used to lose that information when parsing arguments and dropping to the lexer to get the ')'. foo ) bar foo* ) func (foo* ) foo* If we try and expand the final foo, we get an "unterminated argument list invoking macro <func>" error. If we do the right thing and leave it as is, no diagnostics are emitted.

## Important APIs/Data Structures
- Macro definitions under test: func, bar, foo.

## Control Flow
- The test harness drives the file in `preprocess` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.

## Test/Build Signals
- File kind: .c translation unit; line count: 25.
- Harness mode: preprocess.
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Macro definitions present: 3.
