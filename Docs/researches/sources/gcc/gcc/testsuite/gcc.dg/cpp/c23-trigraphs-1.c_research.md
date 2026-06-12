# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-trigraphs-1.c

## Purpose
This compile-only test verifies that trigraph sequences are not treated as active trigraph conversions in standard C23 mode without `-trigraphs`. It compares a string containing raw trigraph spellings against an explicitly de-trigraphized construction and asserts that the raw text remains unchanged in size.

## Important APIs/Data Structures
The important constructs are two `const char` arrays, `a` and `b`, and a `_Static_assert` comparing their `sizeof` values. DejaGnu directives set `-std=c23 -pedantic-errors`, and `dg-prune-output "\\[-Wtrigraphs"` suppresses warning noise so the test focuses on semantic behavior rather than incidental diagnostics.

## Control Flow
There is no runtime execution. Array `a` contains contiguous trigraph-looking text such as `??=` and `??(`. Array `b` is built by adjacent string literals that break up the `??` pairs, guaranteeing literal question-mark characters. `_Static_assert(sizeof a == sizeof b, "checking trigraph conversions")` then enforces that `a` was not transformed into alternate characters by the front end.

## Dependencies
The file depends on GCC's lexical handling of trigraphs in C23 mode, static assertion support, and DejaGnu's compile harness. It includes no headers and no external source files.

## Integration Points
This test integrates the lexer with compile-time constant evaluation. It checks that the language-mode decision about trigraph support is reflected in actual string literal contents, not just in warnings.

## Risks
The test observes only array size, not every byte value, so it is a compact but partial semantic check. It also depends on the precise source spelling of the trigraph sequences and on warning pruning remaining aligned with GCC's emitted text.

## Test/Build Signals
Success is a clean compile under `-std=c23 -pedantic-errors`, with `_Static_assert` passing and trigraph warning output pruned. If trigraph conversion were still active, the array sizes would differ and compilation would fail.
