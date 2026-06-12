# Research: sources/bison/examples/c/calc/calc.y

## Purpose
This grammar is the classic infix calculator example in C. It demonstrates semantic value typing, detailed errors, debug tracing, and a hand-written lexer embedded in the grammar file.

## Important APIs/Data Structures
Key parser interfaces are `%define api.header.include {"calc.h"}`, `%define api.value.type union`, `%define parse.error detailed`, `%define parse.trace`, `%verbose`, token `NUM`, nonterminals `expr`, `term`, and `fact`, and helper functions `yylex`, `yyerror`, and `main`. `yylval.NUM` is the central semantic-value carrier.

## Control Flow
The parser reads zero or more input lines; successful expression lines print the computed value, and error lines call `yyerrok` after consuming newline. `yylex` skips horizontal whitespace, parses floating-point numbers via `scanf`, and otherwise returns single-character tokens; `main` optionally enables `yydebug` and calls `yyparse`.

## Dependencies
It depends only on standard C headers and on the generated parser interface in `calc.h`. Because the scanner is hand-written and embedded, there is no Flex dependency or external token stream abstraction.

## Integration Points
This file integrates directly with the standalone Makefile and `calc/local.mk`, which compile it into an example binary and test. It also acts as the conceptual baseline from which more advanced examples like `pushcalc`, `lexcalc`, and `reccalc` add features.

## Risks
Because the scanner uses `scanf` and raw stdin, malformed number input or locale differences around floating-point parsing could be surprising. Error recovery is intentionally simple, so syntax errors are handled line-by-line rather than with richer context.

## Test/Build Signals
Signals include `%verbose` generation of `calc.output`, runtime `-p` support for `yydebug`, and observable outputs for arithmetic lines. The file is self-testing only through the surrounding example harness, not through internal assertions beyond `abort` on impossible scan failures.
