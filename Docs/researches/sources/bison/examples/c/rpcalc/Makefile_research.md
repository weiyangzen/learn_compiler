# Research: sources/bison/examples/c/rpcalc/Makefile

## Purpose
This standalone Makefile builds the reverse-Polish calculator (`rpcalc`) example directly from its grammar. It is one of the smallest end-to-end build recipes in the examples tree.

## Important APIs/Data Structures
The key interfaces are `BASE`, `BISON`, the `%.y -> %.c/.html/.gv` generation rule, the generic `%: %.c` compilation rule, and `clean`. Because the grammar is self-contained, no separate headers or auxiliary objects are listed.

## Control Flow
A build generates `rpcalc.c` and report files, compiles the generated source into the `rpcalc` executable, and optionally runs it through the `run` target. `clean` removes the executable and generated artifacts.

## Dependencies
It depends on GNU Make, Bison, and a C compiler. The grammar file must carry its own lexer and runtime support code for this minimal recipe to work.

## Integration Points
This Makefile aligns with the integrated build in `rpcalc/local.mk` and with `rpcalc.test`, which checks the program's RPN semantics. It represents the tutorial-style direct build for the simplest postfix calculator example.

## Risks
The recipe is intentionally narrow and becomes inadequate if the example acquires extra source files or headers. Portability is limited in the same way as the other standalone example Makefiles.

## Test/Build Signals
Signals include the `rpcalc` executable and generated `rpcalc.html`, `rpcalc.gv`, and `rpcalc.xml`/`rpcalc.output` artifacts. The interactive `run` target shows the expected usage mode.
