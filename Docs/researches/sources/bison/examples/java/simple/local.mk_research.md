# Research: sources/bison/examples/java/simple/local.mk

## Purpose
This Automake fragment integrates the simpler Java calculator example into the checked build when Java support is enabled. It is structurally identical to the advanced Java fragment but targets the pull-parser grammar and test.

## Important APIs/Data Structures
The important interfaces are the `if ENABLE_JAVA` gate, `check_SCRIPTS`, `TESTS`, `EXTRA_DIST`, the explicit `%D%/Calc.java` generation rule, the `%D%/Calc.class` rule using `javacomp.sh`, `dist_java_simple_DATA`, and `CLEANFILES`.

## Control Flow
When Java support is available, the fragment registers the class file as a check target, adds the corresponding test, runs Bison to generate Java, compiles the output through the helper script, and cleans generated source and classes afterward.

## Dependencies
It depends on Java toolchain detection, Bison's Java backend, `javacomp.sh`, and the shared parser regeneration dependencies. No extra Java library handling is needed.

## Integration Points
This file integrates with `java/simple/Calc.y`, `java/simple/Calc.test`, and the parent Java examples aggregator. It is the Automake analogue of the standalone simple Java Makefile.

## Risks
The main risk is silent feature loss when `ENABLE_JAVA` is false or toolchain detection changes. Since the rules are explicit, any change in generated file names or compiler invocation requirements must be updated manually here.

## Test/Build Signals
Signals include conditional `check_SCRIPTS += %D%/Calc.class`, `TESTS += %D%/Calc.test`, generated `Calc.java`, compiled class files, and cleanup of `%D%/*.class` plus `%D%/Calc.java`.
