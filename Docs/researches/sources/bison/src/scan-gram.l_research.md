# Research: sources/bison/src/scan-gram.l

Purpose
- Implements the main Flex scanner for Bison grammar files, recognizing directives, identifiers, literals, tags, embedded code sections, bracketed identifiers, comments, and syncline directives while producing parser tokens and source locations.

Important APIs/Data Structures
- Exposes `gram_lex`, `gram_scanner_open`, `gram_scanner_close`, `gram_scanner_free`, and `gram_scanner_last_string_free`.
- Maintains scanner-global state such as `scanner_cursor`, `current_file`, `last_string`, and bracketed-identifier bookkeeping.
- Uses many lexical states: comments, escaped strings/characters, tags, after-identifier lookahead, prologue/braced-code/epilogue/predicate code, and bracketed identifiers.

Control Flow
- The `INITIAL` state dispatches directives, punctuation, identifiers, numbers, strings, tags, `%{...%}` prologues, `{...}` braced code, `%?{...}` predicates, and `%%` section delimiters.
- Specialized states capture and normalize comments, string/character escapes, nested angle-bracket tags, and bracketed identifiers, reporting malformed tokens through `unexpected_eof` and `unexpected_newline`.
- Embedded code blocks are accumulated as raw text while preserving nested braces, comments, and strings, then returned as `PROLOGUE`, `BRACED_CODE`, `BRACED_PREDICATE`, or `EPILOGUE`.
- `handle_syncline` updates the current file/line origin from `#line` directives, and `scan_integer` / `convert_ucn_to_byte` validate literals and escapes.

Dependencies
- Includes `complain.h`, `files.h`, `getargs.h`, `gram.h`, `reader.h`, `scan-gram.h`, and `uniqstr.h`.
- Uses location computation helpers and shared scanner support from `flex-scanner.h`.

Integration Points
- Feeds the grammar parser with token kinds and semantic values such as `uniqstr` identifiers, integer literals, string bodies, tags, and raw user code fragments.
- Emits compatibility warnings for Yacc-incompatible constructs and deprecation warnings for older directive spellings.
- Coordinates with the code scanner indirectly by returning code segments for later `$` and `@` translation.

Risks
- This lexer mixes language tokenization with compatibility policy, code-fragment capture, and source remapping, so changes can easily affect both parse correctness and diagnostics.
- The large state machine is sensitive to nesting and escape handling bugs, especially around code blocks and unterminated constructs.
- Global scanner state means the implementation is not reentrant.

Test/Build Signals
- Build requires Flex generation and compatibility with parser token definitions.
- High-value tests cover deprecated directives, section boundaries, malformed comments/strings, nested tags, bracketed identifiers, escaped literals, `%?` predicates, and `#line` remapping.
