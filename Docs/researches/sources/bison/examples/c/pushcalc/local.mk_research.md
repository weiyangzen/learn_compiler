# Research: sources/bison/examples/c/pushcalc/local.mk

## Purpose
This Automake fragment registers the push-parser calculator example as a standard checked program. It is structurally similar to the plain `calc` fragment but packages a parser that exercises different generated APIs.

## Important APIs/Data Structures
The important interfaces are `check_PROGRAMS`, `TESTS`, `EXTRA_DIST`, `nodist_%C%_calc_SOURCES`, `%C%_calc_CPPFLAGS`, `%C%_calc_CFLAGS`, `dist_pushcalc_DATA`, and `CLEANFILES`. `%D%/calc.c: $(dependencies)` remains the parser-regeneration hook.

## Control Flow
Control flow is declarative: include the grammar as a generated source, add the executable and its test to `make check`, publish documentation files, and clean parser byproducts after builds.

## Dependencies
It depends on the examples-wide warning flags and on the generated push-parser code coming from `calc.y`. There are no extra external libraries or Flex prerequisites.

## Integration Points
This fragment integrates with `pushcalc/calc.y`, `pushcalc/calc.test`, and the parent C examples aggregator. It ensures the push-parser example is exercised through the same test harness infrastructure as the pull-parser examples.

## Risks
The risk is mostly hidden API drift: the build-system fragment looks ordinary, so parser-interface regressions only surface when the compiled example is run. As with other generated-source fragments, stale dependency handling can also cause confusing incremental builds.

## Test/Build Signals
Signals are `check_PROGRAMS += %D%/calc`, `TESTS += %D%/calc.test`, and cleanup of generated parser headers, source, and `.output`. Distribution metadata records the grammar, README, and standalone Makefile.
