# Research: sources/flex/tests/bison_yylval.txt

## Purpose
This file is the happy-path HTML-like sample for the Bison semantic-value bridge test. It is designed to exercise text segments, opening tags, closing tags, nesting, and attribute-like noise that should be ignored by the scanner.

## Important APIs / Data Structures
There are no code APIs here. The important structures are nested tags such as `<html>`, `<body ...>`, `<b>test</b>`, and interleaved text nodes including leading whitespace.

## Control Flow
A scanner consumes alternating text runs and tag delimiters. The parser uses those tokens to reduce either plain `TEXT` nodes or `starttag ... endtag` structures while validating that copied token strings are safe to process and free.

## Dependencies
The fixture depends on `bison_yylval_scanner.l` and `bison_yylval_parser.y` for meaning.

## Integration Points
It integrates with a scanner that uses start conditions to distinguish tag parsing from free text, and with a parser that explicitly frees semantic string values after processing.

## Risks
The sample is intentionally forgiving and does not include malformed nesting, attributes that must be preserved, or embedded `<` characters inside text. It therefore proves semantic-value handoff, not HTML correctness.

## Test / Build Signals
Runtime success means the parse completes with no crashes or `yyerror` output, demonstrating that scanner-allocated strings placed into `yylval` are valid through parser consumption and freeing.
