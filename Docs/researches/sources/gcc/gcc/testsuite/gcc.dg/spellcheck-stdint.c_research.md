# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-stdint.c

## Purpose
Missing <stdint.h>. Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

## Important APIs/Data Structures
Defined functions: test_intptr, test_uintptr, test_uint_t. Relevant file-scope state includes char c = INT8_MAX; short s = INT16_MAX; int i = INT32_MAX; long l = INT64_MAX.

## Control Flow
The file contributes helper logic whose flow is crafted to trigger a specific optimization or code-generation path when another test links or compiles it.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Suggestion quality can regress quietly when lookup heuristics or option tables change, producing missing or misleading help text.

## Test/Build Signals
dg-do expects `unspecified`. Key options: `-std=gnu99`. Observed test signals include `dg-error`.
