# Research: sources/cmake/Source/cmGeneratorExpressionParser.cxx

## Purpose
`cmGeneratorExpressionParser.cxx` implements the recursive descent parser that converts a token stream of generator-expression lexer tokens into an evaluator tree. Its job is to preserve plain text segments, recognize `$<...>` expressions, split identifiers and parameters, and recover by treating malformed nested expressions as plain text instead of crashing parsing outright.

## Important APIs/Data Structures
- `cmGeneratorExpressionParser::Parse(...)` is the entry point. It initializes the token iterator and repeatedly delegates to `ParseContent` until the full token vector is consumed.
- `cmGeneratorExpressionParser::ParseGeneratorExpression(...)` is the core parser for `$<...>` constructs. It builds a `GeneratorExpressionContent` node with an identifier subtree and optional parameter subtrees.
- `cmGeneratorExpressionParser::ParseContent(...)` dispatches by token type and either appends `TextContent`, descends into `ParseGeneratorExpression`, or handles separator tokens as top-level text.
- `cmGeneratorExpressionParser::cmGeneratorExpressionEvaluatorVector` is the local alias for `std::vector<std::unique_ptr<cmGeneratorExpressionEvaluator>>`, the parse result container.
- Helper functions `extendText(...)` and `extendResult(...)` coalesce adjacent `TextContent` nodes instead of emitting fragmented text evaluators.
- State is carried in `Tokens`, `it`, and `NestingLevel`. `NestingLevel` distinguishes top-level separator handling from nested syntax enforcement.

## Control Flow
- `Parse` starts at `Tokens.begin()` and loops until `it == Tokens.end()`, consuming exactly one syntactic unit per `ParseContent` call.
- `ParseContent` handles four token classes:
  - `Text`: append or extend text content, with extra top-level comma-merging logic.
  - `BeginExpression`: advance past `$<` and recurse into `ParseGeneratorExpression`.
  - `EndExpression`, `ColonSeparator`, `CommaSeparator`: treat as literal text only at nesting level 0; nested occurrences hit assertions because they should be consumed by `ParseGeneratorExpression`.
- `ParseGeneratorExpression` increments `NestingLevel`, remembers the `$<` token, parses the identifier until `:` or `>`, then either:
  - finalizes an identifier-only generator expression when `>` arrives immediately, or
  - parses colon/comma-delimited parameter lists, preserving repeated `:` inside parameter text and creating a new parameter vector at each comma.
- If nested parsing ends without a matching `>`, the method detects the mismatch through `nestedLevel != NestingLevel` and reconstructs the entire attempted expression as plain text, including the original `$<`, identifier fragments, `:`, and `,` tokens.
- On successful termination, it computes the source span length from the opening `$<` through the closing `>` token and stores identifier plus parameters in `GeneratorExpressionContent`.

## Dependencies
- Depends directly on `cmGeneratorExpressionParser.h`, `cmGeneratorExpressionEvaluator.h`, and the token definitions from `cmGeneratorExpressionLexer.h` included by the header.
- Uses Kitware utility helpers from `cm/memory`, `cmext/algorithm`, and `cmext/memory` for `make_unique`, appending vectors, and reference casts.
- Relies on evaluator subclasses such as `TextContent` and `GeneratorExpressionContent`, which are not defined here but are the concrete nodes emitted by the parser.
- Uses `<cassert>` heavily as the local syntax invariant mechanism instead of runtime diagnostics in this translation unit.

## Integration Points
- This parser sits between lexing and generator-expression evaluation. Its output is an evaluator vector consumed by later compilation/evaluation stages through `cmGeneratorExpressionEvaluator` subclasses.
- `cmGeneratorFileSet.cxx` in this work item reaches the broader generator-expression pipeline by creating `cmGeneratorExpression` instances and calling `Parse(...)` on file-set entries; that parse pipeline ultimately depends on this parser implementation.
- The error-recovery choice to degrade malformed nested expressions back to text affects all generator-expression consumers by allowing partially malformed content to survive as literals.

## Risks
- The file has placeholder comments for invalid empty identifiers instead of explicit diagnostics, so some malformed syntax may only surface later in evaluation or assertion-enabled builds.
- Nested unexpected separator tokens trigger `assert(false)`, which means debug builds catch internal invariant violations but release builds rely on correct lexer/parser coordination.
- Recovery from unmatched `$<` is intentionally lossy with respect to syntax meaning: it preserves text faithfully, but the caller receives literal text rather than a structured error object.
- The parser mutates `NestingLevel` as a shared member. Any future refactor that adds re-entrant or concurrent parsing on one parser instance would break quickly.

## Test/Build Signals
- There are no tests or build rules in this file itself; the main signals are assertions and the explicit malformed-expression recovery path.
- Useful regression signals for this file would be:
  - top-level text with commas remaining merged as one text node,
  - identifier-only expressions such as `$<CONFIG>`,
  - multi-parameter expressions with nested expressions inside parameters,
  - unmatched `$<` sequences becoming literal text rather than hard failures,
  - nested separator misuse tripping assertions in debug builds.
