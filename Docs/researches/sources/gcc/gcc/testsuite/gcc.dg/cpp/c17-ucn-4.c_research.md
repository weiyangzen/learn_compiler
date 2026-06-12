# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c17-ucn-4.c

## Purpose
This file checks that invalid UCN spellings in C17 trigger compatibility diagnostics when `-Wc11-c23-compat` is enabled. It is not testing pedantic conformance directly; it is testing GCC's forward-compatibility warning channel for code that is treated differently relative to newer standard rules.

## Important APIs/Data Structures
The key mechanisms are the DejaGnu directives `dg-do compile`, `dg-options "-std=c17 -Wc11-c23-compat"`, and repeated `dg-warning` comments. The test probes both preprocessor expressions and UTF-32 string literals through `U'\u....'`, `U'\U........'`, `U"..."`, and `U"..."` declarations. There are no user-defined data structures.

## Control Flow
The file follows the same repetitive compile-time pattern as the other UCN tests. For each code point in the covered range, it emits four probes: `\u` and `\U` in a `#if` condition and the same two spellings in string literals. Each site expects the same warning text, allowing the test to validate uniform warning coverage.

## Dependencies
The file depends on GCC's compatibility-warning machinery in addition to the normal C front end and preprocessor. DejaGnu interprets the `dg-warning` directives. There are no header or source includes.

## Integration Points
This test integrates with GCC's standards-evolution diagnostics. It ensures the lexical UCN checker feeds into `-Wc11-c23-compat` consistently across both parser and preprocessor paths instead of only under pedantic mode.

## Risks
The intent of the warning class is subtle, so policy changes to what counts as a C23 compatibility issue could invalidate the expectations. As with the sibling files, the repeated cases are vulnerable to mismatched annotations or accidental coverage drift.

## Test/Build Signals
Success is a compile under `-std=c17 -Wc11-c23-compat` that emits a warning at every annotated site with the message fragment `is not a valid universal character`. Missing warnings or escalation to errors would fail the test.
