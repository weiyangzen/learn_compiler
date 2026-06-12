# Research: sources/distcc/src/strip.c

## Purpose
Builds filtered argv arrays for remote compilation workflows by removing options that should not be sent to the remote compiler or that interfere with preprocessing.

## Important APIs/data structures
- `dcc_strip_local_args()` removes local-only preprocessor and linker-related options.
- `dcc_strip_dasho()` removes output-file selections (`-o` and `-oFILE`) so preprocess output can flow to stdout.
- Both functions allocate a new argv array but alias the string elements from the source vector.

## Control flow
Each function computes the source argv length, allocates a destination array, iterates through the input vector, skips recognized option forms and their arguments as needed, appends retained arguments, then null-terminates and traces the result.

## Dependencies
Uses argv utility helpers such as `dcc_argv_len()` and string predicates from `util.h`, plus distcc logging and exit codes.

## Integration points
These helpers are part of client-side command normalization before distcc decides whether preprocessing happens locally or remotely.

## Risks
The filter list is necessarily incomplete and compiler-specific. Incorrectly stripping or retaining flags can cause remote compile mismatches. Because destination entries alias source strings, callers must only free the array container unless they know the broader ownership model.

## Test/build signals
Good signals are preserved compile correctness across representative flag sets and trace logs showing the expected filtered argv. There are no direct unit tests in this file.
