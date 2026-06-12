# Research: sources/bison/examples/c/calc/local.mk

## Purpose
This Automake fragment registers the basic C `calc` example as a checked program and arranges for its generated parser to be rebuilt when dependencies change. It is the project-integrated form of the standalone `calc` Makefile.

## Important APIs/Data Structures
Its important interfaces are `check_PROGRAMS`, `TESTS`, `EXTRA_DIST`, `nodist_%C%_calc_SOURCES`, `%C%_calc_CPPFLAGS`, `%C%_calc_CFLAGS`, `dist_calc_DATA`, and `CLEANFILES`. `%D%/calc.c: $(dependencies)` is the main regeneration hook.

## Control Flow
When included, the fragment always adds the example binary and test, points Automake at the grammar source, and supplies source/build include paths so the generated header is found correctly. Cleanup removes generated parser files and related scanner leftovers such as `%D%/scan.c` if present from extraction workflows.

## Dependencies
It depends on the example-wide warning flags in `TEST_CFLAGS`, the global `dependencies` variable used for Bison regeneration, and Automake's handling of `nodist_..._SOURCES` for generated sources.

## Integration Points
This file integrates upward into `sources/bison/examples/c/local.mk` and downward into `calc.y` and `calc.test`. It also participates in the documentation extraction/distribution process by listing `calc.y`, `Makefile`, and `README.md` in `dist_calc_DATA`.

## Risks
The risks are mostly build-system related: stale dependency tracking or a mismatch between extracted and generated sources can cause confusing rebuild behavior. Because the example is always enabled, compiler-warning strictness can also break it on new toolchains.

## Test/Build Signals
The signals are explicit: `check_PROGRAMS += %D%/calc`, `TESTS += %D%/calc.test`, and cleanup of `calc.[ch]` plus `calc.output`. Those settings define what `make check` should build and execute.
