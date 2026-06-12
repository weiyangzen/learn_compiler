# Research: sources/bison/examples/java/calc/local.mk

## Purpose
This Automake fragment integrates the advanced Java calculator example into the checked build when Java support is enabled. It explicitly generates Java from the grammar and then compiles it through the project's Java helper script.

## Important APIs/Data Structures
The important interfaces are the `if ENABLE_JAVA` gate, `check_SCRIPTS`, `TESTS`, `EXTRA_DIST`, the explicit `%D%/Calc.java` generation rule, `%D%/Calc.class` compilation through `$(top_builddir)/javacomp.sh`, `dist_java_calc_DATA`, and `CLEANFILES`.

## Control Flow
Under `ENABLE_JAVA`, the fragment registers the class file as a checked target and adds the example's test. The explicit rules then run Bison to produce `Calc.java` and compile it to bytecode; cleanup removes both source and class byproducts.

## Dependencies
It depends on Java feature detection, the Bison Java backend, and the helper script `javacomp.sh` to compile Java sources in a build-tree-friendly way. Regeneration is also tied to the project-wide `dependencies` variable.

## Integration Points
This file integrates with `java/calc/Calc.y`, `java/calc/Calc.test`, and the parent Java examples aggregator. It is the Automake representation of the workflow shown by the standalone Java Makefile.

## Risks
The risk is environment sensitivity: missing Java support or toolchain mismatches can silently remove the example from test coverage. Because the build is expressed with explicit filenames, any change in generated source naming must be mirrored here.

## Test/Build Signals
Signals include conditional `check_SCRIPTS += %D%/Calc.class`, `TESTS += %D%/Calc.test`, generated `%D%/Calc.java`, compiled bytecode, and cleanup of `%D%/*.class` plus `%D%/Calc.java`.
