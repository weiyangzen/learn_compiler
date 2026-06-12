# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-112.c

## Purpose
Checks C2Y octal literal syntax (`0o` and `0O`) when combined with `_BitInt` `wb` suffixes and huge constant-expression arithmetic.

## Important APIs/Data Structures
Two `static_assert` statements compare enormous octal `_BitInt` literals against equivalent hexadecimal values and one derived expression `/ 2wb * 2wb + 1wb`.

## Control Flow
Compile-time only; the file is just the assertions.

## Dependencies
Requires `bitint575` and `-std=c2y`.

## Integration Points
Exercises tokenizer/parser support for new octal literal prefixes, `_BitInt` suffixes, and wide constant folding.

## Risks
Literal parsing changes for C2Y are easy to break in edge cases involving suffixes or very long tokens. This file covers both lowercase and uppercase octal prefixes.

## Test/Build Signals
Compile-only signal through `static_assert`.
