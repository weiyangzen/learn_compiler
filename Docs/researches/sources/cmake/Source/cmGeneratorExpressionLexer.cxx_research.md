# Research: sources/cmake/Source/cmGeneratorExpressionLexer.cxx

## Purpose
This file tokenizes raw generator-expression strings into a lightweight stream of text fragments and structural delimiters. It performs only lexical splitting, not nesting validation or semantic interpretation.

## Important APIs/Data Structures
- `std::vector<cmGeneratorExpressionToken> cmGeneratorExpressionLexer::Tokenize(std::string const& input)` is the only real entry point.
- `InsertText(...)` is a local helper that emits a `Text` token for any non-empty span between delimiters.
- Internal booleans:
  - `SawBeginExpression` records whether any `$<` opener has been seen.
  - `SawGeneratorExpression` becomes true once a `>` is seen after at least one opener.

## Control Flow
`Tokenize(...)` first fast-paths strings without `$`, returning one `Text` token for the whole input. Otherwise it scans the input buffer character by character using raw pointers into the string storage.

When it sees `$<`, it flushes preceding text, emits a `BeginExpression` token of length two, advances past `<`, and marks `SawBeginExpression`. A literal `>`, `:`, or `,` similarly flushes pending text and emits `EndExpression`, `ColonSeparator`, or `CommaSeparator`.

After the scan, any trailing plain text is emitted. The lexer never tracks nesting depth or quoting, so every matching character is tokenized structurally regardless of context; later parser stages must interpret the resulting sequence.

## Dependencies
- Only depends on its own header and the standard `std::vector`/`std::string` facilities already exposed there.

## Integration Points
- Feeds a later parser that builds `TextContent` and `GeneratorExpressionContent` trees.
- `GetSawGeneratorExpression()` exposes a cheap signal to callers that the input contained at least one syntactically generator-expression-like terminator.

## Risks
- The lexer treats every `>`, `:`, and `,` as structural once scanning begins; correctness relies on the parser and node rules to reconstruct intended meaning.
- `SawBeginExpression` is not reset inside `Tokenize()`, so the class is effectively intended for one-shot or fresh-instance use unless callers know its stateful behavior.
- Tokens reference the original input buffer through raw pointers, so downstream consumers must preserve the input string lifetime.

## Test/Build Signals
- Good lexical tests include plain text with no `$`, isolated `$` that should remain text, nested `$<...>` sequences, and comma/colon-heavy content.
- The implementation is tiny and platform-neutral; build sensitivity is minimal, but stateful boolean behavior is worth regression coverage.
