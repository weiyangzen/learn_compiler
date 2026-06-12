# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-22.c

## Purpose
Checks that `_BitInt` declarations and `wb` literals are accepted as first-class C23 constructs, including inside `#if` expressions and under `__extension__` spellings.

## Important APIs/Data Structures
Global variables `a` through `j`, `__extension__`-prefixed declarations and literals, and two preprocessor `#if` tests using `0wb` and `0uwb`.

## Control Flow
There is no executable code. The translation unit succeeds if all declarations and preprocessor conditions are accepted.

## Dependencies
Requires `-std=c23 -pedantic-errors` and the `bitint` target.

## Integration Points
Exercises parser, constant evaluation, preprocessor integer-constant handling, and acceptance of `__extension__` on `_BitInt` syntax in standard C23 mode.

## Risks
Because this is a pure acceptance test, any regression in tokenization or preprocessor treatment of `wb` suffixes will surface immediately.

## Test/Build Signals
Compile-only positive signal with no expected diagnostics.
