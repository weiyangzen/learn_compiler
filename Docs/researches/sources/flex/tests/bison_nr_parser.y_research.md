# Research: sources/flex/tests/bison_nr_parser.y

## Purpose
This Bison grammar validates that a non-reentrant flex scanner can provide semantic values and location data that agree with textual line numbers in the input. It is a parser-side contract test for scanner/parser interoperability rather than a general-purpose language grammar.

## Important APIs / Data Structures
The `%union` contains `int lineno` and `char *str`, enabling typed `LINENO` and `IDENT` tokens. Important interfaces are `yyerror`, Bison location variable `@1.first_line`, and scanner accessor `testget_lineno()`. The helper `process_text` provides a cheap non-null use of semantic strings.

## Control Flow
The grammar reduces a file as one or more `line` productions. Each `line` expects `LINENO ":" " " IDENT "=" IDENT`; on reduction it touches both identifier strings, compares the parsed numeric token with Bison location data and scanner line state, aborts on mismatch, and otherwise reconstructs the line to stdout.

## Dependencies
It includes `config.h`, `bison_nr_parser.h`, and `bison_nr_scanner.h`. It depends on the scanner to set `yylval->lineno`, allocate identifier strings, and keep `testget_lineno()` accurate.

## Integration Points
The parser integrates directly with `bison_nr_scanner.l` token names and with `bison_nr_main.c` as the executable entry point. It is also coupled to flex line tracking via `%option yylineno` on the scanner side.

## Risks
Allocated identifier strings are processed but never freed, which is acceptable for a short-lived test but not for production grammar design. Error handling is intentionally abrupt via `YYABORT`, so it does not model recovery paths.

## Test / Build Signals
Build success requires the generated parser to compile cleanly against the generated scanner header. Runtime success means the parser reproduces each line from `bison_nr.txt` and never emits `Parse failed: Line numbers do not match.`
