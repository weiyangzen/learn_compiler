# Research: sources/coccinelle/parsing_cocci/lexer_cli.mli

## Purpose
This interface describes a small lexer for command-line or mini-language tokenization used around Coccinelle parsing-related CLI input.

## Important APIs/data structures
- `exception Lexical of string`: lexical-error signal.
- `tok : Lexing.lexbuf -> string`: raw token text accessor/helper.
- `type cli_tok = Id of string | NotEq | EqEq | Other of string | EOF`: token vocabulary.
- `pretty_print : cli_tok -> string`: human-readable renderer for tokens.
- `token : Lexing.lexbuf -> cli_tok`: main lexer entrypoint.
- Generated lexer artifacts `__ocaml_lex_tables` and `__ocaml_lex_token_rec`.

## Control flow
The signature implies a standard ocamllex pipeline:
1. caller provides a `Lexing.lexbuf`,
2. `token` repeatedly consumes characters into `cli_tok` values,
3. `tok` and `pretty_print` support diagnostics or parser integration,
4. lexical failures raise `Lexical`.

## Dependencies
- Depends on `Lexing`.
- Generated tables indicate implementation is produced by `ocamllex` or an equivalent lexer generator.

## Integration points
- `cli_tok` is self-contained and not tied to `Parser_cocci_menhir.token`, so this lexer likely feeds a lighter-weight CLI parser rather than the full SmPL grammar.
- `pretty_print` suggests direct use in error messages or debugging output.

## Risks
- The token set is intentionally tiny, so any CLI grammar growth will require interface and lexer updates.
- Exposing generated recursion entrypoints (`__ocaml_lex_token_rec`) ties the interface to code-generation details.

## Test/build signals
- Generated lexer symbols are explicit build artifacts; build success depends on lexer generation staying in sync with this signature.
- The `Lexical` exception and `pretty_print` function indicate expected validation through lexer/parser error-reporting tests.
