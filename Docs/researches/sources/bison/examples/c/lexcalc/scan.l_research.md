# Research: sources/bison/examples/c/lexcalc/scan.l

## Purpose
This Flex scanner is the lexical half of `lexcalc`. It demonstrates how a generated scanner can cooperate with a pure Bison parser by producing prefixed token kinds, semantic values, and precise source locations.

## Important APIs/Data Structures
Important interfaces are `%option nodefault noinput nounput noyywrap`, inclusion of `parse.h`, `YY_USER_ACTION` for column accounting, the `LOCATION_STEP()` macro, and token-return rules for operators, parentheses, numbers, whitespace, newline, invalid characters, and EOF. `yylval->TOK_NUM` and `yylloc` are the main data channels back to the parser.

## Control Flow
Each call to `yylex` first advances the starting location to the previous end, then matches the next token. Numeric tokens use `strtol` and report overflow through `yyerror`; whitespace updates location without returning tokens; invalid characters raise an error and continue scanning.

## Dependencies
It depends on Flex, the parser-generated `parse.h`, `<errno.h>`, `<limits.h>`, and `<stdlib.h>`. The scanner contract is defined by the `YY_DECL` macro emitted from `parse.y`, including the extra `int *nerrs` parameter.

## Integration Points
This file integrates directly with `parse.y`, the build recipes that ensure `parse.h` exists before scanner compilation, and the surrounding `lexcalc` test flow. It is a concrete example of keeping lexical and syntactic concerns in separate generated units.

## Risks
Location accounting is the subtle part: column updates must stay consistent across whitespace, tabs, newlines, and scanner errors or test diagnostics will drift. Integer range checks also depend on correct `errno` handling and the somewhat easy-to-misread overflow predicate.

## Test/Build Signals
Build/test signals include successful generation of `scan.c`, compatibility with the `YY_DECL` signature from `parse.y`, and observable location-bearing diagnostics for invalid characters or out-of-range integers.
