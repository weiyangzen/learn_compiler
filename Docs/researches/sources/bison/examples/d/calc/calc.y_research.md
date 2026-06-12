# Research: sources/bison/examples/d/calc/calc.y

## Purpose
This grammar implements a D-language calculator using Bison's D backend and the push-parser API. It showcases generated token constructors, source locations, D ranges as lexer input, and explicit parser driving from `main`.

## Important APIs/Data Structures
Key interfaces are `%language "D"`, `%define api.parser.class {Calc}`, `%define api.push-pull push`, `%define api.token.constructor`, `%define api.value.type union`, `%define parse.error detailed`, `%define parse.trace`, `%locations`, token constructors like `Symbol.NUM`, the templated `CalcLexer(R)` class, and `main`'s loop around `pushParse`.

## Control Flow
The grammar handles newline-delimited infix arithmetic and error recovery similarly to the C example. Lexer control flows through `CalcLexer.yylex`, which skips whitespace, tracks `Location`, parses integers from a D range, and returns token objects; `main` constructs the lexer and parser, optionally enables debug mode from `YYDEBUG`, then repeatedly feeds tokens to `pushParse` until the parser stops asking for more.

## Dependencies
It depends on D standard library modules such as `std.range.primitives`, `std.stdio`, `std.algorithm`, `std.utf`, `std.uni`, and `std.conv`, plus `core.stdc.stdlib.getenv` for debug toggling. The code also branches on `std.compiler.version_minor` to accommodate differences in `parse` APIs across D versions.

## Integration Points
This file integrates with the standalone and Automake D build rules and conceptually mirrors the C `pushcalc` example in a different backend. It is also a concrete consumer of Bison's generated D `Location`, `Lexer`, `Symbol`, and push-parser APIs.

## Risks
The most fragile part is lexer portability across D compiler/library versions, especially the conditional code for counted integer parsing and location advancement. Because the parser is push-driven, misuse of `pushParse` status codes would also break execution even if the grammar itself stayed correct.

## Test/Build Signals
Signals include use of `PUSH_MORE`, generated token constructors, location-aware error reporting, and successful debug activation via `setDebugLevel(1)`. The executable's exit status comes from lexer-reported errors, which is part of the end-to-end contract.
