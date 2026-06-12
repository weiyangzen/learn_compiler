# Research: sources/bison/examples/c/pushcalc/Makefile

## Purpose
This standalone Makefile builds the push-parser variant of the C calculator example. Its purpose is to show that the build recipe stays simple even when the generated parser exposes the push API instead of the traditional pull entry point.

## Important APIs/Data Structures
The key interfaces are `BASE`, `BISON`, the parser-generation rule that emits `calc.c` and `calc.h`, the standard link rule for `calc`, and `CLEANFILES`. The Makefile itself does not know about push-state APIs; that complexity lives in the grammar-generated code.

## Control Flow
A build runs Bison on `calc.y`, compiles the generated source, links the `calc` executable, and offers `run` to execute it interactively. `clean` removes the executable, object file, generated parser, and report artifacts.

## Dependencies
It depends on GNU Make, Bison, and a C compiler. Because the hand-written token feeder and `main` are embedded in `calc.y`, no extra source files are needed despite the push-parser mode.

## Integration Points
This file pairs with `pushcalc/local.mk` and `pushcalc/calc.y`. It is the direct-build demonstration for one of the parser API variants that Bison's C skeleton supports.

## Risks
The main risk is conceptual rather than build-related: the Makefile looks the same as the pull-parser version, so users may overlook that runtime control flow is entirely different inside the generated program. Like the other standalone files, it is also intentionally non-portable.

## Test/Build Signals
Signals include the `calc` executable and generated `calc.output`, `calc.html`, and `calc.gv` files. The existence of `calc.h` also signals that the generated push-parser interface was emitted successfully.
