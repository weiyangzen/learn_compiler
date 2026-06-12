# Research: sources/bison/examples/d/calc/Makefile

## Purpose
This standalone Makefile builds the push-parser D calculator example from a `.y` grammar into generated D code and then compiles it with `dmd`. It demonstrates the direct workflow for Bison's D backend.

## Important APIs/Data Structures
Important interfaces are `BISON`, `DC`, the `%.y -> %.d/.html/.gv` rule, the generic `%: %.d` compile rule, and `clean`. The Makefile relies on Bison to emit a complete D translation unit.

## Control Flow
Running `make all` generates `calc.d`, compiles it with `dmd`, and leaves the resulting executable available for `run`. `clean` removes the binary, generated D source, reports, and object files.

## Dependencies
It depends on GNU Make, a Bison build with D language support, and the D compiler `dmd`. No auxiliary D source files are listed because the grammar embeds its own lexer and `main`.

## Integration Points
This file pairs with `sources/bison/examples/d/calc/local.mk` in the integrated build and with `calc.y` for the actual parser/lexer logic. It is the simple user-facing recipe for the D push-parser example.

## Risks
The main risks are tool availability and backend compatibility: Bison must support `%language "D"`, and the chosen D compiler must accept the emitted code. Like the other standalone files, it does not attempt portability beyond the default tools named in the file.

## Test/Build Signals
Signals include the generated `calc.d` file, the `calc` executable, and report artifacts `calc.html`, `calc.gv`, and `calc.xml`. Successful compilation by `dmd` is the primary build health check.
