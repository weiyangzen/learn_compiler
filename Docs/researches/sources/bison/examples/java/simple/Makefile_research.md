# Research: sources/bison/examples/java/simple/Makefile

## Purpose
This standalone Makefile builds the simpler Java calculator example directly from its grammar. It mirrors the advanced Java recipe but targets the pull-parser example.

## Important APIs/Data Structures
Important interfaces are `BISON`, `JAVAC`, `JAVA`, the `%.y -> %.java/.html/.gv` generation rule, the `%.class: %.java` compile rule, `run`, and `clean`. The assumptions are the same as the sibling Java Makefile: Bison emits a self-contained `Calc.java` file.

## Control Flow
A normal build generates `Calc.java`, compiles it to `Calc.class`, runs it through `java Calc` on demand, and removes all generated source/class/report files on `clean`.

## Dependencies
It depends on GNU Make, Bison's Java backend, `javac`, and the Java runtime. No extra hand-written Java files are referenced because the grammar contains the lexer.

## Integration Points
This file pairs with `java/simple/local.mk` and `java/simple/Calc.y`. It is the direct-build example for the simplest Java backend configuration in this work item.

## Risks
The risks are the same as the other standalone Java recipe: backend compatibility, JDK compatibility, and the lack of abstraction if emitted file names change. The file intentionally optimizes for readability over portability.

## Test/Build Signals
Signals include generated `Calc.java`, compiled `Calc.class`, and report files such as `Calc.html` and `Calc.gv`. The `run` target documents the expected execution method.
