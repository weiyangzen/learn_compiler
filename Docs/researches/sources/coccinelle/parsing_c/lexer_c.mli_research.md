# Research: sources/coccinelle/parsing_c/lexer_c.mli

## Purpose
This interface defines the low-level tokenization API for the C lexer. It exposes token constructors, helper accessors for lexeme metadata, CPP line-consumption helpers, and the main `token` entry point used by parser orchestration.

## Important APIs/Data Structures
- `exception Lexical of string`: lexer failure channel.
- `tok`, `eoltok`, `tokinfo`, `eoltokinfo`, `eoftokinfo`: helpers for turning the current lexeme into strings or `Ast_c.info`/EOF tokens.
- `keyword_table`, `cpp_keyword_table`, `ibm_keyword_table`: mutable keyword maps from strings to token constructors.
- `no_ifdef_mark`: shared mutable marker used during lexing of ifdef-related regions.
- `token`: primary lexer function returning `Parser_c.token`.
- Specialized scanners such as `char`, `string`, `comment`, `cpp_eat_until_nl`, and `cpp_in_comment_eat_until_nl`.

## Control Flow
- The lexer reads a `Lexing.lexbuf`, dispatches through keyword tables and helper scanners, and emits `Parser_c.token` values.
- The API exposes special-case line eaters for CPP directives and comment contexts, which suggests the lexer handles preprocessor syntax directly rather than leaving all of it to later passes.

## Dependencies
- Uses `Lexing.lexbuf`, `Ast_c.info`, and `Parser_c.token`.
- The keyword tables show tight coupling with parser token constructors.

## Integration Points
- `parse_c.ml` calls `Lexer_c.token` in both file and string parsing paths.
- `parse_string_c.ml` and `parsing_hacks.ml` consume string/comment-related token forms produced by this lexer.

## Risks
- Shared mutable tables and markers mean lexer behavior can vary across runs if initialization order changes.
- The interface exposes many helper functions, so internal lexer invariants are partly public and may constrain future refactors.

## Test/Build Signals
- The `.mli` makes tokenization entry points explicit and type-checked.
- No tests are exposed here; failure behavior is represented only by `Lexical`.
