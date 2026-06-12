# Research: sources/gcc/gcc/gengtype-lex.l

## Purpose
`gengtype-lex.l` is the Flex lexer for `gengtype`. It tokenizes a restricted subset of C/C++ declarations, focusing on constructs relevant to GTY annotations, typedefs, structs/unions/classes, and GC-root declarations.

## Important APIs/Data Structures
- Global lexer state:
  - `struct fileloc lexer_line`
  - `int lexer_toplevel_done`
- `YY_DECL int yylex (const char **yylval)`: lexer entry point expected by the parser.
- Lexer states: `INITIAL`, `in_struct`, `in_struct_comment`, `in_comment`.
- `update_lineno`: increments `lexer_line.line` across multi-line tokens.
- File lifecycle helpers:
  - `yybegin(const char *fname)`
  - `yyend(void)`
- Token classes include `TYPEDEF`, `STRUCT`, `UNION`, `EXTERN`, `STATIC`, `GTY_TOKEN`, `PTR_ALIAS`, `NESTED_PTR`, `USER_GTY`, `SCALAR`, `ID`, `STRING`, `ARRAY`, `CHAR`, `ELLIPSIS`, and `IGNORABLE_CXX_KEYWORD`.

## Control Flow
On each `yylex` entry, the lexer clears `*yylval` and, if `lexer_toplevel_done` was set by the parser, resets itself to `INITIAL` skipping mode. In `INITIAL`, it only recognizes top-level starters such as `typedef`, `struct`, `union`, `class`, `extern`, and `static`, then switches into `in_struct`. In `in_struct`, it tokenizes a constrained declaration grammar: identifiers, scalar-word sequences, GTY markers, punctuation, string literals, array declarators, comments, and selected C++ keywords. Anything outside the supported subset triggers `error_at_line`. Separate comment states consume block comments while tracking line numbers. `yybegin` opens the file and seeds file/line tracking; `yyend` closes it.

## Dependencies
- Includes only `gengtype.h`, relying on it for token codes, allocator helpers like `XDUPVAR`, file tracking, and diagnostics.
- Generated scanner depends on Flex runtime globals such as `yyin`, `yytext`, `yyleng`, `BEGIN`, and start conditions.

## Integration Points
- Feeds token/value pairs into the recursive-descent parser in `gengtype-parse.cc`.
- Shares `lexer_line` and `lexer_toplevel_done` as cross-file state with the parser for diagnostics and top-level resynchronization.
- GTY option names and tokenization conventions must match parser expectations exactly.

## Risks
- The lexer intentionally accepts only a subset of C/C++; unsupported real-world constructs become parse-time or lex-time errors.
- Top-level recognition is line-anchored for several keywords, so unusual formatting may change behavior.
- Many C++ features are collapsed into `IGNORABLE_CXX_KEYWORD` or skipped entirely; correctness depends on `gengtype` only needing GC-relevant declarations.
- Unterminated comments/strings at EOF are diagnosed late by dedicated EOF rules.

## Test/Build Signals
- Opening a file failure is fatal via `perror` + `exit(1)`.
- Useful validation comes from successful parsing of GCC source files known to contain GTY declarations.
- Diagnostics include file and line information through `error_at_line` and the shared `lexer_line` state.
