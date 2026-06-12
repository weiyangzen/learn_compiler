# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/yaccDriver.ml

## Purpose
Wraps the ocamlyacc-generated parser with the same driver shape expected elsewhere, adding minimal syntax-error reporting during bootstrap parsing.

## Important APIs/Data Structures
- Single function `grammar lexer lexbuf`.
- Uses `Parser.grammar`, `Parsing.Parse_error`, `Error.error`, and `Positions.lexbuf`.

## Control Flow
The function delegates to `Parser.grammar`. On `Parsing.Parse_error`, it converts the raw parser exception into a positioned Menhir-style error message.

## Dependencies
Depends on generated parser module `Parser`, standard `Parsing`, and project-specific `Error` and `Positions`.

## Integration Points
This is the ocamlyacc-specific backend behind a unified parser-driver API. It is only relevant when bootstrapping or using the yacc parser path.

## Risks
Error handling is intentionally minimal, so diagnostics will be much thinner than Menhir-native paths. If lexer position tracking is wrong, the reported location will also be wrong.

## Test/Build Signals
The file comment says the path is mostly exercised when `fancy-parser.mly` contains a syntax error during bootstrap stage 2. Successful bootstrap and correct error emission are the real signals.
