# Research: sources/bison/lib/local.mk

## Purpose
This Automake fragment defines the non-gnulib pieces of Bison's internal library and conditionally builds the Yacc compatibility library. It is the packaging layer for small helper sources in `lib/`.

## Important APIs/Data Structures
Important interfaces are `include lib/gnulib.mk`, `lib_libbison_a_SOURCES`, the `if ENABLE_YACC` gate, `lib_LIBRARIES`, `EXTRA_LIBRARIES`, and `lib_liby_a_SOURCES`. The lists decide which sources become part of `libbison.a` versus the optional `liby.a` compatibility library.

## Control Flow
Automake reads the gnulib fragment first, then appends Bison-specific sources (`get-errno` and `path-join`) to `libbison.a`. If Yacc compatibility is enabled, it additionally defines `lib/liby.a` built from `main.c` and `yyerror.c`.

## Dependencies
It depends on Automake, gnulib integration, and the configure-time `ENABLE_YACC` feature test. The file names listed here must match the real helper sources in the `lib/` directory.

## Integration Points
This fragment integrates with `get-errno.c/.h`, `path-join.c/.h`, `main.c`, and `yyerror.c`, and with any top-level Automake file that aggregates library pieces. It is the boundary between helper implementation files and the build products they feed.

## Risks
The primary risk is omission or misclassification: putting a helper into the wrong library, or forgetting to add it here, changes linkage behavior without touching code. Conditional `liby.a` support is especially easy to overlook if Yacc compatibility is not exercised often.

## Test/Build Signals
Signals include successful population of `libbison.a` with four helper files and conditional creation of `lib/liby.a` from the two Yacc-compatibility sources. There are no direct tests in the fragment, but library linkage is its observable output.
