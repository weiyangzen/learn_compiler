# Research: sources/bison/examples/c/bistromathic/parse.y

## Purpose
This is the parser, scanner, symbol table, interactive loop, and readline-completion engine for the `bistromathic` example. Its purpose is to showcase an advanced push-parser with custom errors, LAC-based completion, variables/functions, and localized diagnostics.

## Important APIs/Data Structures
Important parser interfaces include `%define api.pure full`, `%define api.push-pull push`, `%define parse.error custom`, `%define parse.lac full`, and `%param {const user_context *uctx}`. Key data structures are `symrec` for the symbol table, `user_context` for scanner/parser exchange, the `funs[]` initialization table, and helper functions such as `putsym`, `getsym`, `process_line`, `expected_tokens`, `completion`, and `init_readline`.

## Control Flow
The grammar parses expressions, assignments, function application, and special commands while semantic actions mutate the symbol table or produce results. Runtime control starts in `main`, initializes locale support and readline, repeatedly reads a line, then feeds tokens one by one into `yypush_parse`; the completion path separately parses the prefix input, queries `yypstate_expected_tokens`, and synthesizes readline matches.

## Dependencies
It depends on standard C library facilities, `<math.h>`, `<readline/readline.h>`, `<readline/history.h>`, optional `<libintl.h>` for NLS, and parser runtime features such as push-state APIs, LAC, locations, and `yysymbol_name`. The example also assumes translated Bison runtime messages may be available.

## Integration Points
This file integrates with the standalone and Automake build recipes, with `bistromathic.test` for both normal evaluation and completion behavior, and conceptually with the generated C parser skeleton's push/LAC support. It is the most feature-rich consumer in this work item of Bison runtime parser APIs.

## Risks
The code packs scanner, parser support, completion, and localization into one grammar file, so ownership and error-flow bugs can cross subsystems. Completion is especially subtle because it intentionally parses incomplete input and relies on `yypstate_expected_tokens` plus exact symbol naming.

## Test/Build Signals
Signals include push-parser usage (`yypstate_new`, `yypush_parse`, `yypstate_expected_tokens`), explicit LAC configuration, custom diagnostics, and runtime interaction tested by `bistromathic.test`. Successful builds also require the generated parser to expose the expected push-state interfaces.
