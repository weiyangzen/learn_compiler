# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-fields-3.c

## Purpose
Tests of incorrect name initializers. Verify that we get underlines and, where appropriate, fixit hints. Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

## Important APIs/Data Structures
Named aggregates struct foo, union u. Relevant file-scope state includes union u old_style_u = { colour: 3 }; union u c99_style_u = { .colour=3 }.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Suggestion quality can regress quietly when lookup heuristics or option tables change, producing missing or misleading help text.

## Test/Build Signals
dg-do expects `compile`. Key options: `-fdiagnostics-show-caret -std=c99`. Observed test signals include `dg-error`.
