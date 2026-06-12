# Research: sources/cmake/Source/LexerParser/cmExprParser.y

## Purpose
This is the authoritative Bison grammar for CMake's integer expression evaluator. It defines the token set, precedence structure, semantic actions, and regeneration instructions for the generated parser implementation and token header.

## Important APIs/Data Structures
- `%define api.pure`, `%lex-param {yyscan_t yyscanner}`, `%parse-param {yyscan_t yyscanner}`: configure a reentrant parser that shares a scanner handle with the lexer.
- Token declarations for `exp_PLUS`, `exp_MINUS`, `exp_TIMES`, `exp_DIVIDE`, `exp_MOD`, `exp_SHIFTLEFT`, `exp_SHIFTRIGHT`, `exp_OPENPARENT`, `exp_CLOSEPARENT`, `exp_OR`, `exp_AND`, `exp_XOR`, `exp_NOT`, and `exp_NUMBER`.
- Semantic actions call parser-helper methods through `cmExpr_yyget_extra(yyscanner)`:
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
- Nonterminals `exp`, `bitwiseor`, `bitwisexor`, `bitwiseand`, `shift`, `term`, `unary`, and `factor` encode precedence by grammar layering.

## Control Flow
The parse starts at `start`, which accepts a single `exp` and stores the final computed value through `SetResult`. The grammar then descends from lowest-precedence bitwise-or through xor, and, shifts, additive operations, multiplicative operations, unary operators, and finally literals or parenthesized expressions. Each reduction either forwards an existing semantic value or computes a new one immediately. Syntax errors are funneled to `cmExpr_yyerror`, which reports through the helper object.

## Dependencies
- Includes `cmExprParserHelper.h`, `cmExprLexer.h`, and `cmExprParserTokens.h`.
- Requires `YY_DECL` from the lexer header to forward-declare the scanner entry point.
- Depends on helper methods for arithmetic semantics and error reporting instead of implementing all policy inline.
- Regenerates `cmExprParser.cxx` and `cmExprParserTokens.h`.

## Integration Points
- Consumes tokens produced by `cmExprLexer.in.l`/`cmExprLexer.cxx`.
- Hands the final result and semantic-operation edge cases to the helper attached to the scanner.
- Serves as the single source of truth for expression syntax; token and parser outputs are generated from it.

## Risks
- The nonterminal names are slightly counterintuitive relative to their behavior: `exp` handles `|`, `bitwiseor` handles `^`, `bitwisexor` handles `&`, and `bitwiseand` handles shifts. The precedence still works, but the naming can mislead maintainers.
- Any token additions must be synchronized with the lexer specification and the generated token header.
- Error recovery is minimal; the grammar is geared toward evaluating a single expression rather than continuing after malformed input.

## Test/Build Signals
- The comment block records the exact `bison` invocation used for regeneration.
- `%define parse.error verbose` signals an intent to surface richer syntax diagnostics.
- Useful tests would cover operator precedence, associativity, unary binding, parentheses, hexadecimal literals supplied by the lexer, and helper-mediated failure cases like invalid arithmetic operations.
