# Research: sources/bison/examples/c/bistromathic/Makefile

## Purpose
This standalone Makefile builds the interactive `bistromathic` example outside the full Autotools environment. Unlike the simpler calculators, it shows how to compile a parser that depends on `readline`, math functions, and Bison's locale directory.

## Important APIs/Data Structures
The key interfaces are `BASE`, `BISON`, platform-tunable `CPPFLAGS`/`LDFLAGS`, `LIBS`, the `BISON_LOCALEDIR` shell assignment, and the `%.y -> %.c/%.h/%.html/%.xml/%.gv` generation rule. `CPPFLAGS` injects `ENABLE_NLS` and the runtime locale directory expected by translated parser messages.

## Control Flow
A build runs Bison on `parse.y`, compiles `parse.o`, and links `bistromathic` against `readline` and `libm`. `run` launches the interactive shell, while `clean` removes the binary, object files, parser outputs, and report artifacts.

## Dependencies
It depends on GNU Make, Bison, a C compiler, `readline` headers and libraries, and a Bison binary that supports `--print-localedir`. The comment notes that some environments also require `-lintl`, so the recipe intentionally exposes tuning points.

## Integration Points
This standalone file mirrors the richer project integration in `sources/bison/examples/c/bistromathic/local.mk` and builds the same `parse.y` used by `bistromathic.test`. It also demonstrates how NLS and completion support are wired into an example parser.

## Risks
Portability is the obvious risk: include/library paths for `readline`, locale support, and prompt behavior differ widely by platform. Because the Makefile shells out to `bison --print-localedir`, users with a mismatched Bison binary can generate a parser that looks in the wrong place for catalogs.

## Test/Build Signals
Build signals include the `bistromathic` executable and generated parser reports such as `parse.output`, `parse.xml`, `parse.html`, and `parse.gv`. Successful linking against `readline` is the main prerequisite signal.
