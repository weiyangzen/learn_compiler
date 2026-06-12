# Research: sources/bison/examples/c/lexcalc/parse.y

## Purpose
This grammar defines the parser side of `lexcalc`, a calculator example that pairs a pure, location-aware Bison parser with a separate Flex scanner. It showcases parser/scanner interface design more than language complexity.

## Important APIs/Data Structures
Key interfaces are `%define api.header.include {"parse.h"}`, `%define api.pure full`, `%define api.token.prefix {TOK_}`, `%define api.value.type union`, `%define parse.error detailed`, `%locations`, `%define parse.trace`, `%param {int *nerrs}`, token `NUM`, and the `%code provides` block that declares `YY_DECL` and `yyerror`. Semantic values are plain `int` and locations are `YYLTYPE` instances.

## Control Flow
The grammar parses newline-terminated arithmetic expressions and reports division-by-zero as a semantic error via `yyerror` followed by `YYERROR`. `main` optionally enables `yydebug`, initializes an error counter, invokes `yyparse(&nerrs)`, and returns success only if no parse/semantic errors were recorded.

## Dependencies
It depends on the generated `parse.h`, on `scan.l` honoring the declared `YY_DECL`, and on standard C library headers for output and environment access. Because the parser is pure and location-aware, every token must arrive with an explicit semantic value and location.

## Integration Points
This file integrates tightly with `scan.l`, which implements the declared scanner signature and updates locations, and with both the standalone and Automake build recipes. It is the parser half of the example's clean split between syntax handling and lexical analysis.

## Risks
The main risk is interface drift between parser and scanner: token prefixes, location updates, and the `YY_DECL` prototype must all stay aligned. Because semantic errors are funneled through `nerrs`, a forgotten increment or mismatched recovery path would silently alter exit status.

## Test/Build Signals
Signals include generated `parse.h`, debug trace support, detailed error output with locations, and the requirement that `main` return `!!nerrs`. The example's tests also implicitly verify that division by zero is treated as a parser failure path.
