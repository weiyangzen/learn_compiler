# Research: sources/coccinelle/parsing_cocci/lexer_script.mli

## Purpose
This interface describes the lexer for embedded script sections inside semantic patches.

## Important APIs/data structures
- `exception Lexical of string`: lexer failure channel.
- `tok : Lexing.lexbuf -> string`: helper exposing current token text.
- `language : string ref`: mutable indicator of the active scripting language.
- `inc_line : 'a -> unit`: line-counter helper.
- `token : Lexing.lexbuf -> Parser_cocci_menhir.token`: main script-token producer.
- `string` and `cstring`: literal scanners for different quoted-string forms.
- Generated lexer artifacts `__ocaml_lex_tables`, `__ocaml_lex_token_rec`, `__ocaml_lex_string_rec`, and `__ocaml_lex_cstring_rec`.

## Control flow
The signature implies:
1. caller sets or inspects `language`,
2. script text is lexed with `token`,
3. specialized string scanners handle embedded literal modes,
4. `inc_line` maintains source-location accounting,
5. lexical errors raise `Lexical`.

## Dependencies
- Depends on `Lexing` and `Parser_cocci_menhir.token`.

## Integration points
- This lexer likely feeds script-body regions recognized by the main semantic-patch parser, not standalone files.
- The global `language` ref suggests the parser or surrounding lexer communicates the active interpreter/language mode into this module.

## Risks
- Global language state makes nested or concurrent script lexing fragile.
- Exposing generated lexer internals again couples the interface to ocamllex output structure.
- Without richer result types, all failures collapse into `Lexical`.

## Test/build signals
- Build correctness depends on generated lexer functions remaining consistent with this interface.
- The explicit line-increment helper indicates line-sensitive diagnostics are expected in integration tests for embedded scripts.
