# Research: sources/bison/examples/java/simple/Calc.y

## Purpose
This grammar is the simpler Java calculator example built around the default pull-parser interface. It demonstrates the smallest practical Bison Java backend setup with a hand-written `StreamTokenizer`-based lexer.

## Important APIs/Data Structures
Key interfaces are `%language "Java"`, `%define api.parser.class {Calc}`, `%define api.parser.public`, `%define parse.error verbose`, typed `Integer` tokens, the inner `CalcLexer` class implementing `Calc.Lexer`, `getLVal`, `yylex`, and `yyerror`. There are no explicit locations or push-parser APIs here.

## Control Flow
The grammar evaluates newline-delimited arithmetic and includes a few error productions mirroring the advanced Java example. `main` constructs the lexer and parser, calls `parse()`, and exits nonzero if parsing fails. The lexer maps numbers to `NUM`, whitespace to skips, newline to `\n`, and all other single characters directly to token codes.

## Dependencies
It depends on Java I/O classes such as `InputStreamReader`, `Reader`, and `StreamTokenizer`, plus the generated parser class and token constants from Bison's Java backend.

## Integration Points
This file integrates with the standalone and Automake simple-Java build rules and serves as the low-complexity counterpart to `java/calc/Calc.y`. It is the baseline Java backend example before locations, push parsing, and custom errors are introduced.

## Risks
The lexer is intentionally minimal and assumes any unexpected non-number token can be passed through directly, which keeps the example short but limits graceful diagnostics. Because it uses `StreamTokenizer`, behavioral differences in tokenization would directly affect parser input.

## Test/Build Signals
Signals include successful `parse()` execution, verbose error mode, and exact arithmetic outputs. The split between `getLVal()` and `yylex()` also signals that this example uses the pull-parser Java API.
