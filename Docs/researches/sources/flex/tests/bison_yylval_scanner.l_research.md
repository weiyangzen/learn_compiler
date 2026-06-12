# Research: sources/flex/tests/bison_yylval_scanner.l

## Purpose
This reentrant scanner tokenizes a simplified HTML-like stream for the semantic-value bridge test. It is built to exercise tagged start conditions, text token extraction, and `yylval` population for heap-allocated strings.

## Important APIs / Data Structures
Important pieces are start conditions `IN_TAG` and `DISCARD_THRU_GT`, `YY_EXTRA_TYPE enum yesno_t`, `yy_push_state`, `yy_pop_state`, `testget_lval(yyscanner)`, and the `STRDUP` allocator helper. `yyextra` acts as a `NEED_TAG_NAME` flag.

## Control Flow
On startup `YY_USER_INIT` sets `yyextra` to `no`. In `INITIAL`, `"</"` and `"<"` set the flag and push `IN_TAG`, while malformed `<` forms are diverted into `DISCARD_THRU_GT`. Free text becomes a `TEXT` token. Inside `IN_TAG`, `>` pops the state, the first alphanumeric token after `<` or `</` becomes `TAGNAME`, and everything else is discarded. The discard state ignores characters until the next `>`.

## Dependencies
The file depends on `bison_yylval_parser.h`, `config.h`, and generated reentrant bridge support.

## Integration Points
It integrates directly with `bison_yylval_parser.y`, which expects `LT`, `LTSLASH`, `GT`, `TAGNAME`, and `TEXT`. The scanner also relies on the parser to free duplicated strings after use.

## Risks
This scanner ignores most tag-body content and does not retain attributes, so it intentionally under-models HTML. It also leaks if the parser aborts before freeing all pending semantic strings.

## Test / Build Signals
The test succeeds when strings placed in semantic values remain valid through parser processing and freeing, and when malformed `<` sequences are safely skipped rather than crashing the scanner.
