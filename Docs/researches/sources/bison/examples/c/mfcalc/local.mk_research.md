# Research: sources/bison/examples/c/mfcalc/local.mk

## Purpose
This Automake fragment integrates the classic `mfcalc` example into the build and distribution process. It treats the example's extracted tutorial sources as both build inputs and installed documentation.

## Important APIs/Data Structures
Important build structures are `BUILT_SOURCES`, `mfcalc_extracted`, `mfcalc_sources`, `check_PROGRAMS`, `nodist_%C%_mfcalc_SOURCES`, `%C%_mfcalc_CPPFLAGS`, `%C%_mfcalc_CFLAGS`, `%C%_mfcalc_LDADD = -lm`, `dist_TESTS`, `mfcalc_DATA`, and `dist_mfcalc_DATA`.

## Control Flow
The fragment declares the extracted source set, arranges for it to be built before compilation, registers the `mfcalc` program, links it with the math library, and publishes the same extracted tutorial files as documentation data. Cleanup removes generated parser outputs and debugger byproducts.

## Dependencies
It depends on the extraction infrastructure from `sources/bison/examples/local.mk`, on the project-wide warning flags, and on a math library for function support. `%D%/mfcalc.c: $(dependencies)` is the regeneration edge for the parser.

## Integration Points
This file integrates with the manual-extraction pipeline (`extexi`), the `mfcalc.test` script, and the parent C examples aggregator. It is both a build rule and a packaging rule for the tutorial example.

## Risks
The dual role of extracted sources is the main maintenance risk: if extraction output or installed-data lists drift, the example can compile from different content than the documentation ships. Math-library linkage is another common cross-platform failure point.

## Test/Build Signals
Signals include `check_PROGRAMS += %D%/mfcalc`, `dist_TESTS += %D%/mfcalc.test`, installed `mfcalc_DATA`, and `LDADD = -lm`. `BUILT_SOURCES` also signals that tutorial extraction must happen before the example can compile.
