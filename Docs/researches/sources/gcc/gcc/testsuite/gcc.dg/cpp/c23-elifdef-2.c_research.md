# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-elifdef-2.c

## Purpose
This file is the negative companion to `c23-elifdef-1.c`. It verifies that GCC rejects malformed or misplaced uses of `#elifdef` and `#elifndef` in C23 mode and produces specific diagnostics for each error class.

## Important APIs/Data Structures
The test uses preprocess-only DejaGnu directives, `dg-error` annotations, and a few simple macros (`A`, `B`) to control definedness. The key cases are directives without a preceding `#if`, directives placed after `#else`, directives with extra trailing tokens, directives with no macro name, and directives whose macro token is not an identifier.

## Control Flow
The file is organized as a sequence of invalid preprocessor scenarios. The first block emits standalone `#elifdef` and `#elifndef` directives and expects `without '#if'` diagnostics. The next four `#if 1 ... #else ... #elifdef/#elifndef` blocks expect `after '#else'` errors, with companion `dg-error "-:began here"` markers on the opening `#if` lines to validate diagnostic pointing. The remaining blocks put invalid payloads after directives in skipped groups to confirm syntax checking of directive arguments still happens where required.

## Dependencies
The file depends on GCC's C23 preprocessor directive parser and DejaGnu's ability to match several diagnostics in one translation unit. It includes no headers and no helper files.

## Integration Points
This test exercises the parser state machine for conditional directives, especially transitions from `#if` to `#else` and enforcement of argument grammar for the new directive forms. It also checks source-location plumbing for secondary diagnostics that reference the originating `#if`.

## Risks
The test is tightly coupled to exact diagnostic wording and source-line association. If GCC improves or consolidates its preprocessor messages, the expectations may need coordinated updates even when behavior remains correct.

## Test/Build Signals
Passing behavior is a preprocess-only run that emits every annotated `dg-error` under `-std=c23 -pedantic-errors`. Missing an error, producing it on the wrong line, or silently accepting malformed directives would fail the test.
