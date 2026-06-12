# Research: sources/bison/examples/c/calc/Makefile

## Purpose
This standalone Makefile demonstrates the simplest C calculator build: generate a parser from `calc.y`, compile it, and run the resulting program. It is intentionally minimal and suited for users studying direct Bison usage.

## Important APIs/Data Structures
The main interfaces are `BASE`, `BISON`, the `%.y -> %.c/%.h/.html/.xml/.gv` rule, the link rule for `$(BASE)`, and `CLEANFILES`. The Makefile exposes exactly which Bison report artifacts accompany the generated parser.

## Control Flow
The build path is `all -> calc -> calc.o`, with Bison producing the parser and reports before the C compiler links the executable. `run` executes the calculator interactively, while `clean` removes every generated product.

## Dependencies
It depends on GNU Make, a Bison executable with header/report support, and a C compiler. The grammar itself must be self-contained because the Makefile links only the generated `calc.o` translation unit.

## Integration Points
This file is the standalone counterpart to `sources/bison/examples/c/calc/local.mk`, which adds the same example to `make check`, and to `calc.y`, which defines the parser, scanner, and `main`. It is the shortest end-to-end C example in the set.

## Risks
The main limitations are intentional: no portability work, no separate scanner, and no extra libraries. If the grammar begins to depend on auxiliary sources, this Makefile would need to grow explicit object dependencies like the more complex examples.

## Test/Build Signals
The build signals are the `calc` executable and generated parser/report files such as `calc.h`, `calc.output`, `calc.xml`, `calc.html`, and `calc.gv`. The `run` target confirms the example is meant to be executed directly.
