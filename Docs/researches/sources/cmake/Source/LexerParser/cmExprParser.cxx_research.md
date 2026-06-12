# Research: sources/cmake/Source/LexerParser/cmExprParser.cxx

## Purpose
This file is the generated Bison parser implementation for CMake's arithmetic expression evaluator. It consumes `exp_*` tokens from the expression lexer, applies precedence through grammar structure, and delegates arithmetic operations and error handling to the parser helper stored in the scanner's `yyextra`.

## Important APIs/Data Structures
- `int cmExpr_yyparse(yyscan_t yyscanner)`: parser entry point.
- `YY_DECL`: forward declaration of `cmExpr_yylex`, the scanner callback invoked by the parser.
- Grammar semantic actions embedded in the generated reduction code call helper methods:
  - `SetResult`
  - `ShL`
  - `ShR`
  - `Add`
  - `Sub`
  - `Mul`
  - `Div`
  - `Mod`
  - `Neg`
  - `Error`
- `yysymbol_kind_t`, parser state tables, semantic stacks, and Bison runtime helpers form the internal parse machinery.
- `cmExpr_yydebug`: available because `YYDEBUG` is enabled in the prologue.

## Control Flow
Runtime begins at `cmExpr_yyparse`, which repeatedly requests tokens from `cmExpr_yylex(yyscanner)` and drives the LALR parser state machine. When reductions fire, the generated code executes the handwritten actions from `cmExprParser.y`: `start` stores the final numeric result via `SetResult`, bitwise-or/xor/and levels compute with built-in operators or helper-mediated shifts, additive and multiplicative productions call helper arithmetic methods, unary minus calls `Neg`, and parentheses forward the inner expression value. On syntax failure, the generated error path eventually calls `cmExpr_yyerror`, which forwards the message to `cmExpr_yyget_extra(yyscanner)->Error(message)`.

## Dependencies
- Generated from `cmExprParser.y` by GNU Bison 3.8.2.
- Includes `cmExprParserHelper.h`, `cmExprLexer.h`, and `cmExprParserTokens.h`.
- Relies on the companion lexer for tokenization and semantic value population.
- Relies on helper methods to implement operation semantics and diagnostics instead of hard-coding all arithmetic behavior in grammar actions.

## Integration Points
- Parses token streams produced by `cmExprLexer.cxx`.
- The `yyextra` helper object is the main integration seam to the rest of CMake's expression evaluation code.
- Debug tracing can be enabled through `cmExpr_yydebug`, which is useful when integrating or diagnosing precedence and syntax issues.

## Risks
- Most logic sits in generated parser tables, so direct manual edits are fragile; the source of truth is `cmExprParser.y`.
- Semantic correctness depends on helper methods like `Div`, `Mod`, and shifts handling edge cases such as divide-by-zero or invalid shift counts; those guarantees are not visible in this subset.
- The file disables several compiler warnings around generated code, which improves build portability but can hide real issues if handwritten actions become more complex.

## Test/Build Signals
- The prologue preserves the exact `bison` command needed to regenerate the file.
- Warning suppressions for MSVC, GCC, Clang, and NVCOMPILER indicate this generated artifact is expected to build across a wide compiler matrix.
- Effective validation comes from expression parser tests that cover precedence, associativity, unary operators, numeric conversion, and syntax errors, plus clean regeneration and compilation.
