# Research: sources/bison/examples/c/lexcalc/Makefile

## Purpose
This standalone Makefile builds `lexcalc`, the C calculator example that splits parser and scanner responsibilities between Bison and Flex. Its purpose is to demonstrate the extra dependency edges introduced by generated headers and separate scanner compilation.

## Important APIs/Data Structures
The important interfaces are `BASE`, `BISON`, `FLEX`, the parser-generation rule `%.y -> %.c/%.h/...`, the scanner-generation rule `%.l -> %.c`, the explicit `scan.o: parse.h` dependency, and `CLEANFILES` covering parser, scanner, and report byproducts.

## Control Flow
A build generates `parse.c/parse.h` from the grammar, `scan.c` from Flex, compiles both object files, and links them into `lexcalc`. The `run` target executes the result interactively, and `clean` removes generated parser/scanner outputs.

## Dependencies
It depends on GNU Make, Bison, Flex, and a C compiler. The explicit `scan.o: parse.h` rule captures the fact that the scanner includes token and type declarations produced by Bison.

## Integration Points
This Makefile pairs with `lexcalc/local.mk` in the integrated build and with `parse.y` plus `scan.l` for the actual language implementation. It is a clearer teaching artifact than the Automake fragment because the toolchain edges are visible directly.

## Risks
The main risk is header ordering: if `parse.h` is not generated before compiling the scanner, the build fails or picks up stale token definitions. Like the other standalone Makefiles, it is intentionally not portable beyond GNU Make and common Unix toolchains.

## Test/Build Signals
Signals include the `lexcalc` executable, generated parser/scanner sources, and report files like `parse.output`, `parse.xml`, `parse.html`, and `parse.gv`. The explicit header dependency is itself an important build signal.
