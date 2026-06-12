# Research: sources/bison/examples/c/glr/local.mk

## Purpose
This Automake fragment adds the C GLR `c++-types` example to the project build and test suite. It is the standard build-tree wiring around the GLR grammar file and its test.

## Important APIs/Data Structures
Its interfaces are `check_PROGRAMS`, `TESTS`, `EXTRA_DIST`, `nodist_%C%_c___types_SOURCES`, `%C%_c___types_CPPFLAGS`, `%C%_c___types_CFLAGS`, `dist_glr_DATA`, and `CLEANFILES`. `%D%/c++-types.c: $(dependencies)` is the regeneration hook.

## Control Flow
Control flow is straightforward: always register the example binary and test, tell Automake that the grammar is a generated source, set include paths and warning flags, and ensure generated parser artifacts are removed on clean.

## Dependencies
It depends on the example-wide `TEST_CFLAGS`, the `dependencies` variable used by Bison regeneration, and the broader examples build infrastructure. No extra library linkage is needed because the helper code lives inside the grammar.

## Integration Points
The fragment integrates with `sources/bison/examples/c/local.mk`, `c++-types.y`, and `c++-types.test`. It is the build-system boundary between project-wide test execution and the GLR example's parser implementation.

## Risks
Its risks are conventional Automake ones: stale generated-source tracking, overly strict warning flags on newer compilers, or silent omission if the include-path assumptions change. Since the example is single-file, divergence between packaged and generated names is the most likely maintenance bug.

## Test/Build Signals
Signals are `check_PROGRAMS += %D%/c++-types`, `TESTS += %D%/c++-types.test`, and cleanup of `c++-types.[ch]` plus `c++-types.output`. `dist_glr_DATA` shows which source artifacts are expected to ship.
