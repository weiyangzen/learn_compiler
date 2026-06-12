# Research: sources/gcc/gcc/d/dmd/tokens.h

## Purpose
Defines the lexical token enum, expression opcode enum, and concrete token payload structure shared by parsing, semantic analysis, and parts of asm handling.

## Important APIs/data structures
`TOK` enumerates punctuation, literals, keywords, and C/extended-C tokens. `EXP` enumerates frontend expression node opcodes. `Token` stores linked-list chaining, source location, source pointer, token kind, doc comments, and a union for integer, float, string/interpolated, or `Identifier*` payloads. `Token::toChars` converts token kinds to readable spellings.

## Control flow
The lexer fills `Token` objects with kind and payload, the parser consumes `TOK` values to build AST nodes, and semantic/lowering code relies on `EXP` values embedded in expression nodes to dispatch behavior.

## Dependencies
Depends on `root/dcompat.h`, `root/port.h`, and `globals.h`, and forward-declares `Identifier`.

## Integration points
`statement.h` uses `TOK` for foreach direction and scope-guard flavor. `expr.cc` switches heavily on `EXP` to lower expressions. `target.h` also uses `EXP` for vector-op capability queries.

## Risks
`TOK` and `EXP` are serialized into AST/control logic everywhere, so enum churn is high-impact. `Token` uses a large anonymous union, which is efficient but easy to misuse if lexer/parser assumptions drift.

## Test/build signals
Signals include correct tokenization, correct mapping from syntax to expression opcodes, and readable token strings for diagnostics and debugging.
