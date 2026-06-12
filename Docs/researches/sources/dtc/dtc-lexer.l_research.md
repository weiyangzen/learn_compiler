# Research: sources/dtc/dtc-lexer.l

## Purpose
Implements the flex lexer for DTS source files. It tokenizes syntax, handles nested `/include/` files and preprocessor `#line` directives, preserves source locations, and emits typed tokens for the bison parser.

## Important APIs/Data Structures
- Lexer states: `BYTESTRING`, `PROPNODENAME`, and start condition `V1`.
- `YY_USER_ACTION` updates `yylloc` through `srcpos_update()` for every token.
- Token emission covers strings, literals, character literals, labels, path/label references, keywords like `/dts-v1/`, `/plugin/`, `/bits/`, `/incbin/`, delete directives, and punctuation/operators.
- Input-stack helpers `push_input_file()` and `pop_input_file()` manage nested includes through flex buffer stacks.
- `lexical_error()` reports issues and sets `treesource_error`.

## Control Flow
- `/include/ "file"` pushes a new source file onto the lexer stack.
- `#line` directives rewrite current source-position tracking to keep diagnostics accurate after preprocessing.
- Numeric literals and strings are converted into semantic values in `yylval`.
- When encountering `[` or `{`/`;`, the lexer switches states to parse byte strings or property/node names correctly.
- EOF pops include stacks until the original input is exhausted.

## Dependencies
- Consumes parser token definitions from `dtc-parser.tab.h`.
- Uses `dtc.h`, `srcpos.h`, and shared source-file stack helpers such as `srcfile_push()` / `srcfile_pop()`.
- Depends on flex buffer-stack APIs like `yypush_buffer_state()`.

## Integration Points
- Feeds tokens directly into `dtc-parser.y`.
- Source-location fidelity here drives diagnostic quality in both parser errors and `checks.c` validation messages.

## Risks
- The lexer assumes no future use of `yyless()` or `yyunput()` because of the `YY_USER_ACTION` source-position model.
- Include-stack correctness depends on synchronized `srcfile_*` and flex buffer-stack behavior.
- The `V1` state treats unexpected bare labels as probable preprocessing mistakes, which is helpful but opinionated.

## Test/Build Signals
- Generated source is part of `DTC_GEN_SRCS` in `Makefile.dtc`.
- CI builds and dtc runtime tests exercise this lexer indirectly through all DTS parsing.
