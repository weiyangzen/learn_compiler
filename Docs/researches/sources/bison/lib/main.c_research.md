# Research: sources/bison/lib/main.c

## Purpose
This C source provides the tiny default `main` function shipped in Bison's Yacc compatibility library. Its purpose is to let simple generated parsers link against a canonical entry point that just initializes locale handling and calls `yyparse()`.

## Important APIs/Data Structures
The file exports one function, `main(void)`, and declares the parser entry point `yyparse(void)`. There are no additional data structures or helper routines.

## Control Flow
Runtime control flow is linear: call `setlocale(LC_ALL, "")` to enable locale-sensitive behavior, then return the result of `yyparse()`. The file delegates all parsing work to the generated parser.

## Dependencies
It depends on `<locale.h>`, the build's `config.h`, and a linked `yyparse` implementation supplied by generated parser code. Without a parser object providing `yyparse`, this file cannot link meaningfully.

## Integration Points
This source integrates with `yyerror.c` inside the optional `liby.a` defined by `sources/bison/lib/local.mk`. Generated parsers that want Yacc-style default runtime support consume it as their entry point.

## Risks
The main risk is assuming it does more than it actually does: there is no argument handling, file setup, or error translation here. Locale initialization can still affect diagnostic formatting, so even this tiny wrapper participates in user-visible behavior.

## Test/Build Signals
The build signal is successful compilation into `liby.a` when `ENABLE_YACC` is set. At runtime, successful parser execution through `yyparse()` is the only behavioral check.
