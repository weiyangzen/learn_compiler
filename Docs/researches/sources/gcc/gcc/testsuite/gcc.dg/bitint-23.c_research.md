# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-23.c

## Purpose
Checks backward-compatibility warnings in C23 mode when `-Wc11-c23-compat` asks GCC to flag constructs that did not exist before C23.

## Important APIs/Data Structures
Uses the same declarations as `bitint-22.c`, but selected declarations and `#if` conditions carry `dg-warning` expectations for `_BitInt` spellings and `wb` literals.

## Control Flow
Declaration-only translation unit designed to emit warnings but still compile.

## Dependencies
Requires `-std=c23 -pedantic-errors -Wc11-c23-compat`.

## Integration Points
Exercises compatibility-warning machinery while keeping the constructs otherwise valid in C23.

## Risks
Losing these warnings weakens migration guidance for codebases that share sources across C11 and C23 modes.

## Test/Build Signals
Compile-only signal with expected warnings rather than errors.
