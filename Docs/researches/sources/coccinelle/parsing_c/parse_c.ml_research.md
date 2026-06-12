# Research: sources/coccinelle/parsing_c/parse_c.ml

## Purpose
This is the central orchestration module for C/C++ parsing. It lexes files or strings, applies preprocessor-aware token rewrites, performs multi-pass parser recovery with optional macro expansion, recursively parses includes, records parsing statistics, and post-processes the AST for consistency and ifdef shaping.

## Important APIs/Data Structures
- Public entry points: `parse_c_and_cpp`, `parse_c_and_cpp_keep_typedefs`, `parse_cache`, `tokens`, `tokens_of_string`, `parse`, `extract_macros`, `type_of_string`, `statement_of_string`, `cstatement_of_string`, `cexpression_of_string`.
- Parse result types: `line_restriction`, `info_item`, `program2`, `extended_program2`, `'a generic_parse_info`, `parse_info`, `extended_parse_info`.
- Mutable parse state: `tokens_state`, `_defs`, `_defs_builtins`, `tree_stack`, `seen_files`, `header_cache`.
- Error hook: `parse_error_function`.

## Control Flow
- Lexing starts with `tokens2`/`tokens_of_string`, both backed by `Lexer_c.token`.
- Full-file parsing runs through `_parse_print_error_heuristic2bis`: reset lexer-parser state, lex tokens, normalize `#define`/CPP forms with `Parsing_hacks`, build macro tables, then drive `Parser_c.celem` via `get_one_elem`.
- `lexer_function` feeds the parser from mutable token buffers, skipping comments, rewriting identifiers into `TypedefIdent`, and applying context-sensitive lookahead heuristics.
- On parse failure, `get_one_elem` restores typedef state, invokes `Parsing_recovery_c.find_next_synchro`, and returns recovery metadata.
- The main loop retries failed regions across up to four passes, including on-demand macro expansion in passes 3 and 4.
- After parsing a file, the module runs `Parsing_consistency_c.consistency_checking`, `Danger.add_danger`, optional `cpp_ifdef_statementize`, and optional `parse_ifdef_guards`.
- Include directives trigger `handle_include`, which recursively parses headers and updates `Includes_cache`.

## Dependencies
- Tight runtime coupling to `Lexer_c`, `Lexer_parser`, `Parser_c`, `Parsing_hacks`, `Parsing_recovery_c`, `Parsing_consistency_c`, `Parsing_stat`, and `Includes_cache`.
- Also references `Cpp_token_c`, `Token_helpers`, `Danger`, `Semantic_c`, `Visitor_c`, `Includes`, `Flag_parsing_c`, and `Common`.

## Integration Points
- This module is the main parser API exported to the rest of the system.
- It seeds macro definitions via `init_defs_macros` and `init_defs_builtins`.
- It feeds `Includes_cache` during recursive include parsing and returns typedef/macro environments for incremental callers.

## Risks
- The implementation is explicitly non-reentrant because it relies on global mutable lexer/parser state and global macro tables.
- Recovery and macro-expansion passes are heuristic; they can change token meaning between attempts and may hide root-cause syntax problems.
- Include recursion, cache reuse, and typedef inference all depend on consistent global state cleanup.
- `parse_cache` itself warns that cache validity is not sensitive to all macro/include changes.

## Test/Build Signals
- Extensive `Common.profile_code` labels show this module is performance-sensitive and instrumented in production.
- The file records parse quality through `Parsing_stat` and exposes a custom error callback for diagnostics.
- There are no embedded unit tests here; success is signaled by returned ASTs/statistics and by absence of parser/lexer exceptions.
