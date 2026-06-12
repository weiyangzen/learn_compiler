# Research: sources/flex/src/libmain.c

## Purpose
This file provides the default `main()` implementation shipped in `libfl`. It lets simple generated scanners link against the runtime library and run `yylex()` until exhaustion without writing an application entry point.

## Important APIs/data structures
- Declares external `int yylex(void)`.
- Exports `main(int argc, char *argv[])`.

## Control flow
- Ignores command-line arguments.
- Repeatedly calls `yylex()` until it returns `0`.
- Exits the process with status `0`.

## Dependencies
- Depends on a generated scanner providing `yylex`.
- Built into `libfl` by `src/Makefile.am`.

## Integration points
- Supports `%option main`-style standalone scanner use cases and legacy applications expecting a ready-made entry point.

## Risks
- Very limited behavior: no argument processing, error handling, or application lifecycle hooks.
- Linking it accidentally into an application with its own `main()` would conflict.

## Test/build signals
- Its inclusion in `libfl` confirms the runtime library is meant to make trivial scanners easy to ship.
