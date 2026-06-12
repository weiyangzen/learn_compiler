# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c17-ucn-2.c

## Purpose
This file tests the same set of disallowed UCN code points as `c17-ucn-1.c`, but under `-std=c17 -pedantic` rather than `-pedantic-errors`. The goal is to verify GCC still diagnoses the invalid UCNs while classifying them as warnings instead of errors.

## Important APIs/Data Structures
The test relies on DejaGnu control comments: `dg-do compile`, `dg-options`, and many `dg-warning` expectations. The source probes two token classes: wide character constants in `#if` conditions and UTF-32 string literals assigned to `void *` placeholders. There are no custom data structures; the repeated `tuN` and `tUN` declarations simply force literal parsing in normal translation-unit context.

## Control Flow
Like the previous file, execution is entirely compile-time. The source enumerates code points from `0x0000` through `0x0023`, checking each via both `\u` and `\U` notation in a preprocessor expression and again in a string literal. The structure is flat and repetitive so the same diagnostic policy is validated across many lexical inputs.

## Dependencies
The only dependencies are GCC's preprocessor, the C front end's literal parser, and the DejaGnu harness. No headers or helper files are pulled in.

## Integration Points
This test sits on the boundary between GCC's standards-mode logic and its pedantic severity policy. It ensures that the same invalid-UCN rule used in strict C17 mode is preserved, but its emitted severity matches non-error pedantic behavior.

## Risks
The test is sensitive to exact warning text and to any policy refactoring that changes whether diagnostics come from preprocessing or parsing phases. Because it duplicates many cases, future edits can accidentally make one block inconsistent with the rest.

## Test/Build Signals
Passing behavior is a successful compile with one warning at each annotated site and no unexpected hard error. The expected signal is `is not a valid universal character` under `-std=c17 -pedantic`.
