# Research: sources/bison/examples/java/calc/Makefile

## Purpose
This standalone Makefile builds the advanced Java calculator example from a `.y` grammar into generated Java code and then compiles it with `javac`. It is the direct user-facing build recipe for the Java backend example.

## Important APIs/Data Structures
Important interfaces are `BISON`, `JAVAC`, `JAVA`, the `%.y -> %.java/.html/.gv` generation rule, the `%.class: %.java` compile rule, `run`, and `clean`. The Makefile assumes Bison emits a single top-level `Calc.java` file containing the parser and helper classes.

## Control Flow
A normal build generates `Calc.java`, compiles it to `Calc.class`, and offers `run` to execute `java Calc`. `clean` removes the class files and generated source/report artifacts.

## Dependencies
It depends on GNU Make, a Bison build with Java backend support, `javac`, and the Java runtime. No extra Java sources are listed because the grammar embeds its own lexer and helper classes.

## Integration Points
This file pairs with `java/calc/local.mk` and `java/calc/Calc.y`. It is the standalone counterpart to the project-integrated `javacomp.sh` invocation used in the Automake build.

## Risks
The main risks are backend and JDK compatibility: emitted Java must compile on the local toolchain, and the single-file assumption must stay true. As with the other standalone example Makefiles, portability and dependency abstraction are intentionally minimal.

## Test/Build Signals
Signals include generated `Calc.java`, compiled `Calc.class`, and report artifacts `Calc.html`, `Calc.gv`, and `Calc.xml`. The `run` target shows the example is intended to be executable directly from the build directory.
