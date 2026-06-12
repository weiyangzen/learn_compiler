# Research: sources/gcc/gcc/testsuite/gcc.dg/spellcheck-options-16.c

## Purpose
Verify that we don't offer non-recoverable options as suggestions for misspelled -fsanitize-recover= arguments (PR driver/78877). Exercises GCC diagnostic suggestion machinery for misspelled identifiers, types, options, parameters, or standard-library names.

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
dg-do expects `compile`. Key options: `-fsanitize-recover=threed`. Observed test signals include `dg-error`, `dg-bogus`.
