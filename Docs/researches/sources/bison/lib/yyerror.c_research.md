# Research: sources/bison/lib/yyerror.c

## Purpose
This source provides the default `yyerror` function for Bison's Yacc compatibility library. Its purpose is to give simple generated parsers a conventional error printer when the user does not supply their own implementation.

## Important APIs/Data Structures
The file exports `int yyerror(char const *message)`. It has no custom data structures; it simply forwards the error string to `stderr` and returns `0`.

## Control Flow
Runtime control flow is linear: print the message with `fputs`, append a newline with `fputc`, and return `0`. There is no branching or recovery logic in the function itself.

## Dependencies
It depends on `<stdio.h>`, `config.h`, and on generated parser code calling `yyerror` with a null-terminated string. The return value convention matches classic Yacc expectations rather than a richer error object model.

## Integration Points
This file integrates with `main.c` inside the optional `liby.a` defined in `lib/local.mk`. Parsers linked against that library get both the default entry point and default error printer.

## Risks
The risk is mostly semantic mismatch: modern generated parsers often use custom or location-aware `yyerror` signatures, so this implementation only fits the simplest compatibility cases. It also hardcodes stderr printing with no localization or formatting policy beyond a newline.

## Test/Build Signals
The build signal is successful compilation into `liby.a` under `ENABLE_YACC`. At runtime, any parser linked against the compatibility library should at least emit plain text error lines through this function.
