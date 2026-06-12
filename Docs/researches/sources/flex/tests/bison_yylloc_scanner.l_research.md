# Research: sources/flex/tests/bison_yylloc_scanner.l

## Purpose
This reentrant scanner is designed to test Bison location passing independently from flex’s built-in `yylineno` value. It deliberately stores a synthetic counter in `yyextra` while placing the textual number from the input into `yylloc->first_line`.

## Important APIs / Data Structures
Key interfaces are `%option reentrant bison-bridge bison-locations yylineno`, `yyextra`, `yylval`, `yylloc`, and the local `STRDUP` helper. `YY_EXTRA_TYPE int` turns scanner extra data into an integer line counter.

## Control Flow
The indented prologue initializes `yyextra` to `1` on first entry. For each leading digit run at the start of a line, the scanner writes the current synthetic counter into `yylval->lineno`, increments that counter, parses the textual number into `yylloc->first_line`, and returns `LINENO`. Other rules emit punctuation, allocate identifier strings, skip newlines, or terminate on unexpected input.

## Dependencies
It depends on `bison_yylloc_parser.h` for token and semantic definitions, `config.h`, and generated reentrant flex support.

## Integration Points
This file is tightly integrated with `bison_yylloc_parser.y`, whose semantic action compares scanner-maintained and location-maintained line values. `bison_yylloc_main.c` supplies the scanner lifecycle.

## Risks
The dual line-number scheme is intentionally artificial and could be confusing if reused outside this test. Like sibling scanners, it allocates identifier strings without local cleanup and hard-terminates on unexpected characters.

## Test / Build Signals
The critical signal is equality among the synthetic counter, Bison location field, and parser expectations for each record. Clean generation of bridge functions and successful parsing of `bison_yylloc.txt` indicate the interface is sound.
