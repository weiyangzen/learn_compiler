# Research: sources/flex/tests/bison_yylval_parser.y

## Purpose
This grammar tests whether a reentrant flex scanner can safely populate Bison semantic values with heap-allocated strings. It uses a tiny HTML-like language so the parser repeatedly consumes and frees tag names and text nodes.

## Important APIs / Data Structures
The `%union` contains `char *str` for both `TAGNAME` and `TEXT`. Important parser hooks are `%parse-param { void* scanner }`, `%lex-param { void* scanner }`, `yyerror`, and the helper `process_text`, which dereferences strings before they are freed.

## Control Flow
The `html` nonterminal accepts either a single text node, a wrapped `starttag html endtag`, concatenated trailing text, or nested tag structures. Each semantic action processes the incoming string and immediately frees it, making lifetime handling part of the test itself.

## Dependencies
The grammar depends on `bison_yylval_scanner.l` for exact token production and on generated headers from Bison. It also includes `config.h`.

## Integration Points
This parser is tightly coupled to the scanner’s start-condition model for tags versus free text. `bison_yylval_main.c` provides the runtime entry point and scanner lifecycle.

## Risks
The grammar does not validate matching tag names, so it is not a semantic HTML checker. Coverage is focused on `yylval` transport and freeing discipline rather than language correctness or recovery from malformed markup.

## Test / Build Signals
The main signal is absence of crashes while processing and freeing scanner-allocated strings. Successful compilation and a quiet parse of `bison_yylval.txt` indicate that the Bison bridge contract is working.
