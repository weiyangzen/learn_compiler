# Research: sources/bison/examples/d/calc/local.mk

## Purpose
This Automake fragment integrates the D push-parser calculator example into the build and test suite when D support is enabled. It directly invokes Bison and the D compiler instead of treating the generated D file as a normal Automake source.

## Important APIs/Data Structures
Its important interfaces are the `if ENABLE_D` gate, `check_SCRIPTS`, `TESTS`, `EXTRA_DIST`, the explicit `%D%/calc.d` generation rule, the `%D%/calc` compile rule invoking `$(DC)`, `dist_calcd_DATA`, and `CLEANFILES`.

## Control Flow
When D support is available, the fragment registers the executable script-like target and its test. The explicit rules first generate `calc.d` with Bison and then compile that file into `%D%/calc`; cleanup removes both generated source and binary outputs.

## Dependencies
It depends on `ENABLE_D`, the Bison executable, the configured D compiler `$(DC)`, and the global `dependencies` variable that triggers regeneration when parser-support inputs change.

## Integration Points
This file integrates with `d/calc/calc.y`, `d/calc/calc.test`, and the parent `sources/bison/examples/d/local.mk`. It is the Automake expression of the same workflow shown more simply in the standalone D Makefile.

## Risks
The risk is mostly environment sensitivity: if D support is partially configured, the example may disappear from `make check`, and if compiler flags drift the fragment has little abstraction to catch it. Because the build rules are explicit, any change in emitted file naming must be updated by hand.

## Test/Build Signals
Signals include conditional `check_SCRIPTS += %D%/calc`, test registration, the generated `%D%/calc.d` file, and cleanup of `%D%/calc` plus `%D%/calc.[do]`.
