# Research: sources/bison/examples/c/reccalc/parse.y

## Purpose
This grammar implements `reccalc`, a calculator that can recursively parse subexpressions embedded as parenthesized strings. It demonstrates a reentrant Flex scanner, a pure Bison parser, recursive parsing via `yy_scan_string`, and explicit result/error structs shared across parser invocations.

## Important APIs/Data Structures
Key interfaces are the `result` struct, the declared `yyscan_t` type, `%define api.pure full`, `%define api.token.prefix {TOK_}`, `%define api.value.type union`, `%define parse.error detailed`, `%define parse.trace`, `%verbose`, `%param {yyscan_t scanner}{result *res}`, token types `NUM` and `STR`, and helper functions `parse`, `parse_string`, and `yyerror`.

## Control Flow
The main parser evaluates arithmetic lines and writes the last computed value into `res`. When it encounters a `STR` token, it recursively calls `parse_string` to parse the captured substring with a fresh scanner and parser state, then either propagates nested errors or uses the nested value as the semantic result. `main` toggles debug mode via `YYDEBUG`, calls `parse()`, and returns failure if any errors were accumulated.

## Dependencies
It depends on the reentrant scanner API declared in `scan.h`, on Flex buffer helpers like `yy_scan_string` and `yy_delete_buffer`, and on standard C facilities for varargs error reporting and output. The parser and scanner are tightly coupled through the shared `result` object.

## Integration Points
This file integrates directly with `scan.l`, which produces `STR` tokens and the reentrant scanner functions, and with the standalone/Automake build recipes that coordinate generated headers. Conceptually it is the most parser-recursive example in this work item.

## Risks
Recursive parsing introduces resource-management and error-propagation risks: each nested parse must create and destroy a scanner cleanly, and nested `nerrs` must be merged into the parent without double-reporting. Because strings are heap-allocated tokens with a `%destructor`, ownership mistakes are another obvious hazard.

## Test/Build Signals
Signals include successful use of `yy_scan_string`, `%destructor` for `STR`, `result`-based exit status, and debug-mode support through `YYDEBUG`. The example should fail on any nested parse error, not just top-level syntax errors.
