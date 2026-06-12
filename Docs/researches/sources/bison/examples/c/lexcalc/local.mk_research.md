# Research: sources/bison/examples/c/lexcalc/local.mk

## Purpose
This Automake fragment adds the Flex-based `lexcalc` example to the checked build when a working Flex is available. Its main job is to express generated-source ordering that Automake cannot infer cleanly from Bison/Flex outputs alone.

## Important APIs/Data Structures
Important build structures include the `if FLEX_WORKS` gate, `check_PROGRAMS`, `TESTS`, `nodist_%C%_lexcalc_SOURCES`, `%C%_lexcalc_CPPFLAGS`, and the special dependency shims `%D%/lexcalc-scan.o: %D%/parse.c` plus the pre-1.16 compatibility target. `CLEANFILES` removes both parser and scanner byproducts.

## Control Flow
Under `FLEX_WORKS`, the fragment registers the program and test, points Automake at the grammar/header/scanner source trio, and sets include paths. Separate dependency rules then force scanner compilation to wait until Bison has produced `parse.h`, even though Automake primarily sees `parse.c` as the formal generated output.

## Dependencies
It depends on Flex feature detection, on the examples-wide build variables, and on the grammar/scanner contract where `scan.l` includes `parse.h`. The comment explicitly notes why `BUILT_SOURCES` is avoided here.

## Integration Points
This file integrates with `lexcalc/parse.y`, `lexcalc/scan.l`, `lexcalc.test`, and the parent `sources/bison/examples/c/local.mk`. It is the Automake translation of the manual dependencies shown more simply in the standalone Makefile.

## Risks
The risk is incremental-build correctness: if the fake dependency edges stop matching Automake's internal object naming, parallel builds can race and compile the scanner before `parse.h` exists. Feature gating on Flex also means the example's presence in CI depends on tool availability.

## Test/Build Signals
Signals include conditional registration of `%D%/lexcalc`, `%D%/lexcalc.test`, and the cleanup of `parse.[ch]`, `scan.c`, and `parse.output`. The special object prerequisites are themselves explicit build-health indicators.
