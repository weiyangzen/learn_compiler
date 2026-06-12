# Research: sources/bison/examples/d/simple/calc.y

## Purpose
This grammar is the simpler D calculator example built around the default pull-parser interface. It demonstrates the D backend with a hand-written lexer and minimal parser configuration, without push parsing or location tracking.

## Important APIs/Data Structures
Key interfaces are `%language "D"`, `%define api.parser.class {Calc}`, `%define parse.error detailed`, the explicit `%union { int ival; }`, token type annotations like `%token <ival> NUM`, the `CalcLexer(R)` class, and `main`, which constructs the parser and calls `parse()` directly.

## Control Flow
The grammar evaluates newline-delimited infix arithmetic, prints successful results, and recovers from `error` on a line boundary. `CalcLexer.yylex` consumes a D input range, skips spaces, parses integers through `std.conv.parse`, returns token kinds for operators and newline, and sets `exit_status` via `yyerror` on failures; `main` simply calls `p.parse()` and returns the lexer's status.

## Dependencies
It depends on D standard modules for ranges, I/O, Unicode classification, and conversion, plus the Bison-generated D parser API. Unlike the more advanced D example, it does not use token constructors or explicit locations.

## Integration Points
This file integrates with the standalone and Automake simple-D build rules and acts as the low-complexity counterpart to `d/calc/calc.y`. It shows the baseline shape of a Bison-generated D parser before push-mode and location support are added.

## Risks
The main risk is that the lexer assumes any non-whitespace, non-digit character should map directly to a known token or trigger `assert(0)`. That keeps the example small but makes unexpected input a hard failure path rather than a graceful diagnostic.

## Test/Build Signals
Signals include successful use of the generated `Calc` parser class, direct `parse()` execution, and exact numeric outputs for arithmetic lines. The grammar's explicit `%union` is also a signal that this example uses the older typed-value style rather than token constructors.
