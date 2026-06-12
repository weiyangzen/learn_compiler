# Research: sources/bison/examples/java/calc/Calc.y

## Purpose
This grammar implements the advanced Java calculator example with push parsing, custom syntax errors, locations, and a hand-written Java lexer. It demonstrates the shape of a nontrivial Bison-generated Java parser and the runtime contracts around `push_parse`, `Context`, and `Location`.

## Important APIs/Data Structures
Key interfaces are `%language "Java"`, `%define api.parser.class {Calc}`, `%define api.parser.public`, `%define api.push-pull push`, `%define parse.error custom`, `%locations`, `%define parse.lac full`, `%define parse.trace`, token declarations with typed `Integer` semantic values, the nested `CalcLexer` class, and support classes `Position` and `PositionReader`. `reportSyntaxError`, `yyerror`, `getToken`, `getValue`, and `getLocation` are the main runtime methods.

## Control Flow
The grammar parses newline-delimited arithmetic, equality checks, exponentiation, and some deliberate error productions. `main` creates the scanner and parser, optionally enables debug mode via `-p`, then repeatedly fetches a token/value/location triple from the scanner and feeds it to `push_parse` until the parser accepts or fails. The scanner tracks exact positions through `PositionReader`, and `reportSyntaxError` queries expected tokens from the parser context to produce custom diagnostics.

## Dependencies
It depends on Java I/O classes such as `BufferedReader`, `InputStreamReader`, `StreamTokenizer`, and custom inner classes for position tracking. It also depends on Bison's Java backend generating `Calc`, `Calc.Context`, `Calc.Location`, token constants, and push-parser status codes.

## Integration Points
This file integrates with the standalone and Automake Java build rules and with `Calc.test`, which exercises the generated class file through the shared examples harness. It is the Java analogue of the more advanced C/C++ calculator examples that use custom errors and LAC.

## Risks
The tight coupling between scanner methods and generated parser interfaces is the main risk: any mismatch in token/value/location protocol breaks parsing immediately. Custom error reporting is also fragile because it relies on parser-context queries and stable token names.

## Test/Build Signals
Signals include `push_parse` usage, `parse.lac full`, custom `reportSyntaxError`, and location-aware `yyerror` output. The example's `main` exits nonzero unless the parser reaches `YYACCEPT`, which is the primary behavioral contract.
