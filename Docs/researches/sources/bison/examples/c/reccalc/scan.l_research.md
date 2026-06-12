# Research: sources/bison/examples/c/reccalc/scan.l

## Purpose
This reentrant Flex scanner tokenizes `reccalc` input and captures balanced parenthesized substrings as recursive `STR` tokens. Its main purpose is to demonstrate scanner-managed buffering and start conditions for nested-text extraction.

## Important APIs/Data Structures
Important interfaces are `%option reentrant`, start condition `SC_STRING`, the dynamic string buffer maintained by `nesting`, `str`, `capacity`, and `size`, the `STR_APPEND()` macro, and token rules returning `TOK_PLUS`, `TOK_MINUS`, `TOK_STAR`, `TOK_SLASH`, `TOK_NUM`, `TOK_STR`, `TOK_EOL`, and `TOK_EOF`.

## Control Flow
In the initial state the scanner returns arithmetic operators, numbers, whitespace, and newline tokens. On `(` it switches to `SC_STRING`, increments nesting depth, appends inner text until the matching closing parenthesis reduces nesting to zero, then null-terminates the accumulated buffer and returns it as a `TOK_STR` semantic value for recursive parsing.

## Dependencies
It depends on Flex's reentrant API, `parse.h` for token kinds and semantic types, and standard headers for assertions, numeric conversion, allocation, and integer range checking. The scanner also relies on the parser supplying `result *res` so lexical errors can be reported consistently through `yyerror`.

## Integration Points
This file integrates with `reccalc/parse.y`, which consumes `TOK_STR` tokens by recursively invoking the parser, and with the build-system logic that generates both `scan.c` and `scan.h`. It is the lexical mechanism that makes the example recursive rather than merely infix.

## Risks
The dynamic buffer and nesting logic are the risk center: mismatched parentheses, allocation failures, or forgotten resets would corrupt later scans. Because `str` persists across matches inside the scanner invocation, ownership of the returned buffer must align exactly with the parser's `%destructor` behavior.

## Test/Build Signals
Signals include generation of both scanner source and header, correct production of `TOK_STR` for balanced parenthesized substrings, and error reporting for out-of-range integers or invalid characters. Successful recursive evaluation in the example program is the end-to-end proof that the scanner contract works.
