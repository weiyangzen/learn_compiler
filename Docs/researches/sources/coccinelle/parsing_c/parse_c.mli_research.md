# Research: sources/coccinelle/parsing_c/parse_c.mli

## Purpose
This interface defines the public API of the parsing pipeline. It exposes parse result types, macro-definition initialization, full-file parsing, cache-aware parsing, tokenization helpers, string-to-AST helpers, commentized-token printing, and the shape of parser error callbacks.

## Important APIs/Data Structures
- Result types: `line_restriction`, `program2`, `extended_program2`, `toplevel2`, `info_item`, `'a generic_parse_info`, `parse_info`, `extended_parse_info`.
- Global macro tables: `_defs`, `_defs_builtins`.
- Setup functions: `init_defs_macros`, `init_defs_builtins`.
- Main APIs: `parse_c_and_cpp`, `parse_c_and_cpp_keep_typedefs`, `parse_cache`.
- Utility APIs: `extract_macros`, `tokens`, `tokens_of_string`, `parse`, `type_of_string`, `statement_of_string`, `cstatement_of_string`, `cexpression_of_string`, `print_commentized`, `program_of_program2`.
- Error contract: `parse_error_function`.

## Control Flow
- The signatures expose two main parse paths: a simple parse returning `program2` plus stats, and an extended parse that preserves typedef and macro environments.
- `parse_cache` makes cache use conditional on an external "has changes" signal.
- String parsing helpers show that the parser can be reused for both snippets and full files.

## Dependencies
- The API depends on `Ast_c`, `Parsing_stat`, `Lexer_parser.identkind`, `Cpp_token_c.define_def`, `Common.scoped_h_env`, and `Parser_c.token`.

## Integration Points
- Downstream tools can choose between raw tokenization, AST parsing, macro extraction, or cache-aware parsing without touching implementation internals.
- The extended parse types support incremental workflows that want to carry typedef or macro state across parses.

## Risks
- Global macro tables are public, so callers can observe or mutate parser-wide state.
- The exposed types are detailed and parser-specific, which makes consumers sensitive to internal representation changes.

## Test/Build Signals
- The `.mli` provides strong type-level documentation for the central parser boundary.
- No test helpers are exposed; diagnostic support is limited to statistics and the customizable parse error callback.
