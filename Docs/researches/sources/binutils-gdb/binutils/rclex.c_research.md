# Research: sources/binutils-gdb/binutils/rclex.c

Source group: `group-000161-3787209624bc`
Grouped report: `Docs/researches/groups/group-000161-3787209624bc_research.md`

## `sources/binutils-gdb/binutils/rclex.c`
- Purpose: Hand-written lexer for Windows `.rc` resource scripts. It tokenizes keywords, numbers, strings, Unicode strings, braces, and preprocessor line directives for the parser in `rcparse`.
- Important symbols/configuration: `rcdata_mode` switches between regular strings and sized string tokens for `RCDATA`; `suppress_cpp_data` filters irrelevant C-preprocessor output via `IGNORED_TOKEN`; `initial_fn` tracks the primary input file for header suppression. `keywds[]` maps resource-language keywords to parser tokens. `yylex()` is the main scanner entrypoint.
- Dependencies: Works against `cpp_pipe` output, shared parser globals (`rc_lineno`, `rc_filename`, `yylval`), token definitions from `rcparse.h`, and resource/codepage helpers from `windres.h`. Uses `safe-ctype` predicates heavily.
- Integration role: Sits between preprocessed RC text and the yacc/bison parser. `cpp_line()` interprets `#line`-style directives and `#pragma code_page(...)`, updating current filename, line number, and active codepage. String helpers (`handle_quotes`, `handle_uniquotes`) normalize RC/C-style escapes and adjacent-literal concatenation before semantic parsing.
- Risks: Header suppression uses filename suffix heuristics and can hide included `.h` content unexpectedly; the comment explicitly calls this out. Token buffer growth in `rclex_tok_add_char()` is manual. String escape handling is byte-oriented for normal strings and 16-bit-code-unit-oriented for Unicode strings, so malformed escape/input mixtures depend on parser-side handling. `BLOCK` does a recursive `yylex()` call to inspect its argument, which is subtle control flow.
- Study notes: Read `yylex()` with helpers `cpp_line()`, `rclex_string()`, `read_digit()`, `handle_quotes()`, and `handle_uniquotes()`. The file mixes lexical concerns with some semantic preprocessing, especially codepage and `BLOCK` special-casing.
