# Research: sources/bison/examples/c/bistromathic/local.mk

## Purpose
This Automake fragment makes the `bistromathic` example part of the regular build and test suite when the platform supports it. It captures the extra compile/link requirements that the interactive example needs beyond plain parser generation.

## Important APIs/Data Structures
The important build structures are the `ENABLE_BISTROMATHIC` conditional, `check_PROGRAMS`, `TESTS`, `nodist_%C%_bistromathic_SOURCES`, target-specific `CPPFLAGS`, `CFLAGS`, `LDADD`, and the cleanup/distribution variables. The target-level `CPPFLAGS` inject both `BISON_LOCALEDIR` and `LOCALEDIR` into the generated program.

## Control Flow
The fragment declares `parse.y` as the generated-source input, ties `%D%/parse.c` to `$(dependencies)`, and under `ENABLE_BISTROMATHIC` registers the binary plus its test. Cleanup removes generated parser files and build-tree byproducts after test or install operations.

## Dependencies
It depends on project feature detection for `ENABLE_BISTROMATHIC`, shared libraries `$(LIBREADLINE)` and `$(LIBINTL)`, and the source/build include directories needed by the generated parser. The example also assumes the project-level `localdir` variable points at runtime catalogs.

## Integration Points
This file integrates with `bistromathic.test`, `parse.y`, and the parent `sources/bison/examples/c/local.mk`. It is the Automake equivalent of the standalone Makefile's platform wiring for NLS and readline.

## Risks
The main risks are conditional coverage gaps and link fragility: if `ENABLE_BISTROMATHIC` is wrong or readline/intl detection is flaky, the example silently drops from `make check` or links incorrectly. Because parser messages are translated, mismatched locale paths can produce runtime surprises rather than compile failures.

## Test/Build Signals
The clearest signals are the conditional `check_PROGRAMS += %D%/bistromathic`, `TESTS += %D%/bistromathic.test`, and `LDADD = -lm $(LIBREADLINE) $(LIBINTL)`. `CLEANFILES` and `dist_bistromathic_DATA` show the expected generated and shipped artifacts.
