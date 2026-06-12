# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-fields.c

## Purpose
Verify that we don't offer nonsensical suggestions. Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

## Important APIs/Data Structures
Defined functions: test, test2, test3, test4, test5, test6. Named aggregates struct foo, struct s, struct j, union u, struct has_anon.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Suggestion quality can regress quietly when lookup heuristics or option tables change, producing missing or misleading help text.

## Test/Build Signals
dg-do expects `compile`. Observed test signals include `dg-error`, `dg-bogus`.
