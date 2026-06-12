# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-options-5.c

## Purpose
Verify that we provide suggestions (with arguments) for the "-fno-" variant of "-fsanitize=" when it is misspelled (PR driver/69265). Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

## Important APIs/Data Structures
The file is mostly declarative and relies on dg directives plus a small set of externally-defined symbols rather than rich local APIs.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Suggestion quality can regress quietly when lookup heuristics or option tables change, producing missing or misleading help text.

## Test/Build Signals
dg-do expects `compile`. Key options: `-no-sanitize=all`. Observed test signals include `dg-error`.
