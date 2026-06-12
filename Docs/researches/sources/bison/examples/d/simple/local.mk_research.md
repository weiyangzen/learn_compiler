# Research: sources/bison/examples/d/simple/local.mk

## Purpose
This Automake fragment integrates the simpler D calculator example into the checked build when D support is enabled. It mirrors the push-parser D fragment but targets the pull-parser grammar and test.

## Important APIs/Data Structures
Important interfaces are the `if ENABLE_D` gate, `check_SCRIPTS`, `TESTS`, `EXTRA_DIST`, the explicit Bison rule for `%D%/calc.d`, the D compiler rule for `%D%/calc`, `dist_simpled_DATA`, and `CLEANFILES`.

## Control Flow
When enabled, the fragment registers `%D%/calc` as a checked target, adds `%D%/calc.test`, generates the D source from the grammar, compiles it with `$(DC)`, and cleans the generated binary and object/source files afterward.

## Dependencies
It depends on `ENABLE_D`, Bison's D backend, the configured D compiler, and the same `dependencies` regeneration hook used by the other generated examples.

## Integration Points
This file integrates with `d/simple/calc.y`, `d/simple/calc.test`, and the parent D examples aggregator. It is the Automake equivalent of the standalone simple-D Makefile.

## Risks
The risks are the same as the sibling D fragment: feature detection can silently disable the example, and any change in emitted file names or compiler expectations must be reflected manually. Because the example is small, failures will usually surface as missing build targets rather than semantic bugs in this fragment.

## Test/Build Signals
Signals include conditional test registration, explicit generation of `%D%/calc.d`, compilation to `%D%/calc`, and cleanup of `%D%/calc` plus `%D%/calc.[do]`.
