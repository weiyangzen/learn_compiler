# Research: sources/flex/tests/bison_nr.txt

## Purpose
This file is the canonical input for the non-reentrant Bison/Flex line-number integration test. It provides four uniformly formatted records that let the parser verify that numeric prefixes, token text, and flex line tracking stay synchronized.

## Important APIs / Data Structures
No code APIs live here. Structurally, each line is `NNNN: IDENT=ident`, combining a human-readable line number, separator tokens, and two identifiers with different case.

## Control Flow
The file is consumed one line at a time. The scanner emits `LINENO`, `COLON`, `SPACE`, `IDENT`, `EQUAL`, `IDENT`; the parser checks that the parsed integer matches both Bison location data and `testget_lineno()`.

## Dependencies
Meaning depends on `bison_nr_scanner.l` and `bison_nr_parser.y`, which define the token contract and the validation logic.

## Integration Points
This fixture binds together scanner-side `yylineno`, parser-side `@1.first_line`, and reconstructed stdout output. The mixed-case identifiers also ensure the parser handles token text, not just punctuation.

## Risks
Because the content is perfectly regular, it does not exercise syntax errors, blank lines between records, or malformed numeric prefixes. It is best viewed as a focused contract test, not a grammar stress test.

## Test / Build Signals
The expected output is the same four lines reproduced to stdout. Any parse abort or line-number mismatch indicates an integration bug between flex location handling and Bison semantic actions.
