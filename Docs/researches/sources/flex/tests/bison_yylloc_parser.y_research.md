# Research: sources/flex/tests/bison_yylloc_parser.y

## Purpose
This grammar tests reentrant Bison/Flex location passing where the scanner is supplied explicitly as a parse parameter. It validates that parser location data and scanner-reported line state remain in agreement even when the scanner is opaque to the parser.

## Important APIs / Data Structures
The `%union` again carries `int lineno` and `char *str`. Important APIs are `%parse-param { void* scanner }`, `%lex-param { void* scanner }`, `testget_lineno(scanner)`, and `yyerror(YYLTYPE *location, void* scanner, const char* msg)`.

## Control Flow
The `file` nonterminal accumulates repeated `line` productions. On each `line` reduction, the action uses `process_text` to touch both identifiers, checks `$1` against `@1.first_line` and `testget_lineno(scanner)`, aborts on mismatch, and otherwise prints the normalized record.

## Dependencies
The grammar depends on `bison_yylloc_scanner.l` to emit matching token kinds and to maintain scanner-side line state. It also depends on generated Bison location support types from `bison_yylloc_parser.h`.

## Integration Points
This parser is the central consumer of the reentrant scanner contract. It integrates scanner parameter passing, Bison location objects, and the generated header interface used by `bison_yylloc_main.c`.

## Risks
The grammar still leaks allocated identifier strings and offers no recovery strategy. Its error callback discards both `location` and `scanner`, which is fine for a focused test but not for richer diagnostics.

## Test / Build Signals
A good run prints the input lines unchanged and never reaches the explicit mismatch error. Build success verifies that Bison-generated prototypes align with the reentrant flex bridge declarations.
