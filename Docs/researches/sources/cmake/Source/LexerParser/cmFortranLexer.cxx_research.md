# Research: sources/cmake/Source/LexerParser/cmFortranLexer.cxx

## Purpose
This file is the generated flex scanner implementation for CMake's Fortran dependency/parser frontend. It tokenizes Fortran source, preprocessor directives, strings, statement boundaries, and buffer transitions, while delegating input and some stateful string/file handling to the external `cmFortranParser` helper API.

## Important APIs/Data Structures
- `YY_DECL int yylex(yyscan_t yyscanner)`, macro-renamed to `cmFortran_yylex`.
- Reentrant scanner support: `yyscan_t`, `YY_BUFFER_STATE`, lifecycle APIs (`cmFortran_yylex_init`, `cmFortran_yylex_init_extra`, `cmFortran_yylex_destroy`), and buffer APIs (`cmFortran_yy_scan_string`, `cmFortran_yypush_buffer_state`, etc.).
- Start conditions from the source lexer are compiled into state machinery for `free_fmt`, `fixed_fmt`, `str_sq`, and `str_dq`.
- Generated action code calls helper functions:
  - `cmFortranParser_Input`
  - `cmFortranParser_StringStart`
  - `cmFortranParser_SetOldStartcond`
  - `cmFortranParser_GetOldStartcond`
  - `cmFortranParser_StringAppend`
  - `cmFortranParser_StringEnd`
  - `cmFortranParser_FilePop`
- `YY_BUFFER_STATE cmFortranLexer_GetCurrentBuffer(yyscan_t yyscanner)`: handwritten helper appended after the generated scanner to expose the current flex buffer.

## Control Flow
The scanner loop in `cmFortran_yylex` reads input through the overridden `YY_INPUT`, which delegates to `cmFortranParser_Input`. The DFA recognizes string starts and switches into quoted-string start conditions, accumulates continued string contents, returns `UNTERMINATED_STRING` on newline termination failures, maps comments and line endings to `EOSTMT`, recognizes C preprocessor and Fortran preprocessor directives, emits language keywords like `MODULE`, `USE`, `INTERFACE`, and `SUBMODULE`, returns generic `WORD` tokens for identifiers, and classifies punctuation such as commas, colons, parentheses, and assignments. On EOF it calls `cmFortranParser_FilePop(yyextra)` to support nested include-style scanning and only returns `YY_NULL` when the file stack is exhausted. The rest of the file is standard flex runtime for buffers, allocation, state transitions, and teardown.

## Dependencies
- Includes `cmStandardLexer.h` and embeds rules from `cmFortranLexer.in.l`.
- Includes `cmFortranParser.h` and `cmFortranParserTokens.h`.
- Uses `strdup`, `strchr`, and `strlen` in generated actions for string token handling.
- Depends heavily on `yyextra` being a parser-owned context with input, string assembly, and file-stack services.

## Integration Points
- Feeds tokens into the external Fortran parser/token consumer defined outside this subset.
- Provides public scanner APIs that allow parser drivers to manage nested buffers and scanner lifetime.
- `cmFortranLexer_GetCurrentBuffer` is an explicit escape hatch for code that needs direct access to flex's current buffer object.

## Risks
- Direct edits are fragile because the file is generated; the source of truth is `cmFortranLexer.in.l`.
- `strdup`-allocated strings imply ownership transfer to parser-side code; leaks or double-frees depend on downstream token handling.
- The scanner encodes subtle fixed-format versus free-format continuation rules, so small regex changes can break legacy Fortran handling.
- EOF behavior depends on `cmFortranParser_FilePop`; incorrect helper logic could create infinite include-pop loops or premature termination.

## Test/Build Signals
- The `.in.l` source documents the exact `flex` command and post-generation patch steps required to produce this file.
- The generated code exposes a full reentrant API and custom buffer helper, indicating integration with nontrivial parser drivers and nested-file workflows.
- Strong validation signals would be tests for fixed/free format strings, directive recognition, nested includes, comments, statement termination, and unterminated string handling, plus successful regeneration and compilation.
