# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-typenames.c

## Purpose
PR c/70339. Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

## Important APIs/Data Structures
Named aggregates struct something, struct some_thing, struct foo_t, union bar_t, enum baz; typedefs something_t, int64_t. Relevant file-scope state includes typedef struct something {} something_t; some_thing_t test_5; struct some_thing test_6; typedef long int64_t.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Suggestion quality can regress quietly when lookup heuristics or option tables change, producing missing or misleading help text.

## Test/Build Signals
dg-do expects `compile`. Key options: `-fdiagnostics-show-caret`. Observed test signals include `dg-error`, `dg-bogus`.
