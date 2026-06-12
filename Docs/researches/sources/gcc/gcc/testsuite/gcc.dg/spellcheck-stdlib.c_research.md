# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-stdlib.c

## Purpose
Missing <stddef.h>. Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

## Important APIs/Data Structures
Defined functions: test_stdio_h, test_stdlib, test_errno_h, test_stdarg_h, test_INT_MAX. Relevant file-scope state includes void *ptr = NULL; ptrdiff_t pd; wchar_t wc; size_t sz.

## Control Flow
The file contributes helper logic whose flow is crafted to trigger a specific optimization or code-generation path when another test links or compiles it.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Suggestion quality can regress quietly when lookup heuristics or option tables change, producing missing or misleading help text.

## Test/Build Signals
dg-do expects `unspecified`. Observed test signals include `dg-error`, `dg-bogus`.
