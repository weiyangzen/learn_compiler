# Research: sources/bison/examples/c/rpcalc/local.mk

## Purpose
This Automake fragment integrates the classic `rpcalc` tutorial example into the checked build and documentation install set. It follows the same extracted-source pattern as `mfcalc`.

## Important APIs/Data Structures
Important structures are `BUILT_SOURCES`, `rpcalc_extracted`, `rpcalc_sources`, `check_PROGRAMS`, `nodist_%C%_rpcalc_SOURCES`, `%C%_rpcalc_CPPFLAGS`, `%C%_rpcalc_CFLAGS`, `%C%_rpcalc_LDADD = -lm`, `dist_TESTS`, `rpcalc_DATA`, and `dist_rpcalc_DATA`.

## Control Flow
The fragment ensures extracted sources exist before build, registers the example binary, compiles it with strict test-warning flags, links the math library, and publishes the same extracted source as installed documentation. Cleanup removes generated parser artifacts afterward.

## Dependencies
It depends on the extraction mechanism from `examples/local.mk`, on the examples-wide C warning flags, and on a math library. The parser source is regenerated when `$(dependencies)` change.

## Integration Points
This file integrates with `rpcalc.test`, the parent C examples aggregator, and the extraction workflow that produces `rpcalc.y`. It is both a build rule and a packaging rule for the tutorial example.

## Risks
As with `mfcalc`, the main risk is drift between extracted tutorial text and build inputs, plus platform-specific math-library linkage issues. Because the example is simple, most failures will be build-system rather than parser-logic problems.

## Test/Build Signals
Signals include `check_PROGRAMS += %D%/rpcalc`, `dist_TESTS += %D%/rpcalc.test`, documentation installation through `rpcalc_DATA`, and cleanup of `rpcalc.[ch]` and `rpcalc.output`.
