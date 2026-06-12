# Research: sources/distcc/src/implicit.c

## Purpose
- Detects and rewrites invocations where the compiler name is implicit rather than occupying `argv[0]`.

## Important APIs/Data Structures
- Exports one function: `dcc_find_compiler(char **argv, char ***out_argv)`.
- Uses filename classification helpers `dcc_is_source` and `dcc_is_object` to decide whether the first argument looks like an input file rather than a compiler.
- Produces a rewritten argv array via copying or prepending.

## Control Flow
- Checks whether `argv[1]` begins with `-` or names a source/object file.
- If so, it copies the original argv unchanged because the compiler is already in the expected position.
- Otherwise it prepends or rewrites the argv vector so later argument scanners see a canonical compiler-first command line.

## Dependencies
- Depends directly on `implicit.h`, `filename.c` helpers, and unlisted argv-copy utilities.
- Uses `exitcode.h` for error propagation through shared return-code conventions.

## Integration Points
- Feeds directly into command-line scanning tools and the main distcc client argument pipeline.
- Helps normalize front-end wrappers or alternate invocation styles before scheduling decisions are made.

## Risks
- Heuristic detection can misclassify unusual wrapper commands or nonstandard tool invocations.
- Because it rewrites argv vectors, memory ownership and null termination must stay exact.

## Test/Build Signals
- Small but strategically important normalization layer.
- `h_scanargs.c` is a built-in standalone consumer that helps validate this interface.
