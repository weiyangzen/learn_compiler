# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-stdbool.c

## Purpose
Missing <stdbool.h>. Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

## Important APIs/Data Structures
Defined functions: test_true, test_false. Relevant file-scope state includes bool b.

## Control Flow
The file contributes helper logic whose flow is crafted to trigger a specific optimization or code-generation path when another test links or compiles it.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Suggestion quality can regress quietly when lookup heuristics or option tables change, producing missing or misleading help text.

## Test/Build Signals
dg-do expects `unspecified`. Key options: `-std=c99`. Observed test signals include `dg-error`.
