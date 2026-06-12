# Research: sources/flex/tests/bison_nr_scanner.l

## Purpose
This scanner tokenizes the simple `NNNN: NAME=value` format used by the non-reentrant Bison integration test. Its main responsibility is to feed both semantic values and usable location metadata into the parser.

## Important APIs / Data Structures
Important interfaces are `yylval`, `yylloc`, `yylineno`, `testget_lineno()`, and the local `STRDUP` helper used to heap-copy identifier text. `%option bison-locations yylineno` enables line tracking and location support for generated tokens.

## Control Flow
At line start, `^[[:digit:]]+` converts the numeric prefix into two channels: it stores the current scanner line in `yylval->lineno` and stores the textual number in `yylloc->first_line`. Single-character rules emit punctuation tokens, identifier runs become heap-allocated `IDENT` values, newline tokens are discarded, and any unknown character terminates scanning.

## Dependencies
The scanner includes `bison_nr_parser.h` for token definitions and semantic types, plus `config.h`. It depends on Bison-generated `yylval`/`yylloc` conventions and on the parser freeing or tolerating leaked identifier strings.

## Integration Points
It is tightly coupled to `bison_nr_parser.y`, which expects exact token names and the scanner’s line bookkeeping strategy. `bison_nr_main.c` supplies stdin through generated globals.

## Risks
`STRDUP` allocates for every identifier and nothing in this file frees those strings. The scanner also conflates textual line numbers with actual source line counts, so malformed input can terminate immediately instead of producing diagnostic tokens.

## Test / Build Signals
The main signal is that parsed line numbers agree across `yylval`, `yylloc`, and `testget_lineno()`. Clean compilation with location support and correct replay of `bison_nr.txt` indicate the scanner is wired correctly.
