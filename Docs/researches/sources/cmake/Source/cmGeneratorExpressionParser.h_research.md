# Research: sources/cmake/Source/cmGeneratorExpressionParser.h

## Purpose
`cmGeneratorExpressionParser.h` declares the parser object responsible for turning lexer tokens into a vector of generator-expression evaluator nodes. It is a compact interface header that exposes only the constructor and top-level parse entry point while keeping recursion helpers and parser state private.

## Important APIs/Data Structures
- `struct cmGeneratorExpressionParser` is the parser type. It is stateful for one token vector and one active parse walk.
- `cmGeneratorExpressionParser(std::vector<cmGeneratorExpressionToken> tokens)` takes ownership of the token sequence by value, then stores it immutably.
- `using cmGeneratorExpressionEvaluatorVector = std::vector<std::unique_ptr<cmGeneratorExpressionEvaluator>>` defines the parser output format and the working container used during recursive parsing.
- `void Parse(cmGeneratorExpressionEvaluatorVector& result)` is the only public operation. The caller supplies the destination vector.
- Private helpers `ParseContent(...)` and `ParseGeneratorExpression(...)` model the two parsing levels: generic token consumption and `$<...>` subgrammar handling.
- Private state consists of:
  - `it`: the current token iterator,
  - `Tokens`: the owned token vector,
  - `NestingLevel`: the parser’s current expression depth.

## Control Flow
- The public API suggests a single-use parse walk over `Tokens`: construct parser with tokens, call `Parse`, and let the parser fill the result vector incrementally.
- The split between `ParseContent` and `ParseGeneratorExpression` indicates a recursive descent design with explicit nesting tracking.
- Because `Tokens` is `const`, control flow consumes tokens only by advancing `it`; it never rewrites the lexical stream.

## Dependencies
- Includes `cmGeneratorExpressionEvaluator.h` for the abstract evaluator base and the result vector’s element type.
- Includes `cmGeneratorExpressionLexer.h` for `cmGeneratorExpressionToken`.
- Uses `<memory>` and `<vector>` for ownership and storage.
- Carries `cmConfigure.h` as a standard project configuration include.

## Integration Points
- The header is the narrow interface used by generator-expression compilation code that already has a tokenized expression and needs a parsed evaluator tree.
- Because it exposes `cmGeneratorExpressionEvaluatorVector`, downstream code is expected to operate on evaluator-node ownership directly instead of receiving a higher-level AST wrapper.
- The parser’s design fits the same subsystem used by file-set entry compilation in `cmGeneratorFileSet`, where generator expressions are parsed and later evaluated against build contexts.

## Risks
- `it` is a member iterator with no in-class initialization beyond declaration. The implementation must set it before any helper runs, so misuse of the object outside the intended `Parse` flow would be unsafe.
- The interface does not expose any explicit error channel. Failures are therefore expected to be encoded as parser recovery, assertions, or later evaluator-stage diagnostics.
- Because the parser stores the entire token vector, large expressions imply per-parser ownership and memory retention until the parser instance is destroyed.

## Test/Build Signals
- The header itself provides structural build signals:
  - all required types are forward-included rather than forward-declared, so compilation depends on stable evaluator and lexer interfaces,
  - copy/move policy is implicit; default struct semantics mean callers should avoid accidental reuse during active parsing.
- Relevant integration tests are those that compile expressions through the parser API and inspect the resulting evaluator node sequence and nesting behavior.
