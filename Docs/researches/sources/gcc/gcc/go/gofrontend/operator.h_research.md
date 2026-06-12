# Research: sources/gcc/gcc/go/gofrontend/operator.h

## Purpose
`operator.h` is the shared enum definition for all operator and punctuation tokens recognized by the gccgo lexer and consumed by later parsing stages. It is a compact contract file rather than an implementation file.

## Important APIs and Data Structures
- `enum Operator` defines every operator token class the lexer can emit, starting with `OPERATOR_INVALID`.
- The enum covers logical and comparison operators (`OPERATOR_OROR`, `OPERATOR_ANDAND`, `OPERATOR_EQEQ`, `OPERATOR_NOTEQ`, `OPERATOR_LT`, `OPERATOR_LE`, `OPERATOR_GT`, `OPERATOR_GE`).
- Arithmetic and bitwise operators are represented explicitly (`OPERATOR_PLUS`, `OPERATOR_MINUS`, `OPERATOR_OR`, `OPERATOR_XOR`, `OPERATOR_MULT`, `OPERATOR_DIV`, `OPERATOR_MOD`, `OPERATOR_LSHIFT`, `OPERATOR_RSHIFT`, `OPERATOR_AND`, `OPERATOR_NOT`, `OPERATOR_BITCLEAR`, `OPERATOR_CHANOP`).
- Assignment-family operators have dedicated enum values (`OPERATOR_EQ`, `OPERATOR_PLUSEQ`, `OPERATOR_MINUSEQ`, `OPERATOR_OREQ`, `OPERATOR_XOREQ`, `OPERATOR_MULTEQ`, `OPERATOR_DIVEQ`, `OPERATOR_MODEQ`, `OPERATOR_LSHIFTEQ`, `OPERATOR_RSHIFTEQ`, `OPERATOR_ANDEQ`, `OPERATOR_BITCLEAREQ`, `OPERATOR_PLUSPLUS`, `OPERATOR_MINUSMINUS`).
- Punctuation tokens are also normalized into the same enum (`OPERATOR_COLON`, `OPERATOR_COLONEQ`, `OPERATOR_SEMICOLON`, `OPERATOR_DOT`, `OPERATOR_ELLIPSIS`, `OPERATOR_COMMA`, `OPERATOR_LPAREN`, `OPERATOR_RPAREN`, `OPERATOR_LCURLY`, `OPERATOR_RCURLY`, `OPERATOR_LSQUARE`, `OPERATOR_RSQUARE`).

## Control Flow
There is no executable control flow in this header, but it is central to lexer/parser flow. `lex.cc` maps raw characters and character sequences into these enum values, stores them inside `Token`, and later parser code branches on the resulting `Operator` values instead of re-reading source text.

## Dependencies
- This file is standalone apart from the C++ preprocessor include guard.
- It is included by `lex.h`, which exposes `Operator` through token construction and accessors.
- Downstream parser and debugging code depend on the exact enum spellings defined here.

## Integration Points
- `Lex::three_character_operator`, `two_character_operator`, and `one_character_operator` in `lex.cc` must remain synchronized with this enum.
- `Token::make_operator_token`, `Token::op()`, and `Token::print()` in the lexer layer rely directly on these values.
- Parser grammar logic treats these enums as canonical token identities for expressions, assignments, declarations, delimiters, and semicolon insertion behavior.

## Risks
- Because the enum is the single shared representation of operators, adding or reordering members can break switch statements, debug printers, or serialized assumptions elsewhere in the frontend.
- `OPERATOR_INVALID` is used as the sentinel for failed recognition. Any consumer that forgets to reject it may mis-handle malformed input as a real token.
- `OPERATOR_ELLIPSIS` exists even though `lex.cc` handles `...` through a dedicated `.` branch instead of the generic operator helpers, so future maintainers need to remember that not all operator recognition lives in one switch.

## Test and Build Signals
- The header itself has no build-time logic beyond the include guard, but any mismatch between this enum and lexer/parser switch statements will surface as compile warnings, missing-case bugs, or incorrect token printing.
- Regression tests for lexing and parsing operator-heavy code are the practical signal that this contract is still aligned with the implementation.
