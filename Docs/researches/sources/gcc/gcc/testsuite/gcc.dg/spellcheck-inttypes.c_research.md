# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-inttypes.c

## Purpose
Prevent AIX from implicitly including inttypes.h. Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

## Important APIs/Data Structures
Defined functions: test_printf, test_scanf. Headers pulled in: stdint.h, stdio.h, stdint.h. Relevant file-scope state includes int8_t i8; int16_t i16; int32_t i32; int64_t i64.

## Control Flow
The file contributes helper logic whose flow is crafted to trigger a specific optimization or code-generation path when another test links or compiles it.

## Dependencies
Direct textual dependencies are stdint.h, stdio.h, stdint.h.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Suggestion quality can regress quietly when lookup heuristics or option tables change, producing missing or misleading help text.

## Test/Build Signals
dg-do expects `unspecified`. Key options: `-std=c99`. Observed test signals include `dg-error`.
