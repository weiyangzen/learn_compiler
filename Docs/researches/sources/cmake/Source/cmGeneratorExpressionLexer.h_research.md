# Research: sources/cmake/Source/cmGeneratorExpressionLexer.h

## Purpose
This header declares the token type and lexer used to break generator-expression source text into plain-text spans and structural separators.

## Important APIs/Data Structures
- `struct cmGeneratorExpressionToken` stores:
  - `TokenType`
  - `Content` as a raw pointer into the original string
  - `Length`
- Token kinds are `Text`, `BeginExpression`, `EndExpression`, `ColonSeparator`, and `CommaSeparator`.
- `class cmGeneratorExpressionLexer` exposes:
  - default constructor
  - `Tokenize(std::string const& input)`
  - `GetSawGeneratorExpression() const`
- Internal flags `SawBeginExpression` and `SawGeneratorExpression` retain scan state.

## Control Flow
The public contract is simple: tokenize an input string, then optionally query whether a generator expression was observed. The state flags show that lexing is not purely functional; the object carries information from tokenization into later inspection.

## Dependencies
- Standard library `std::string`, `std::vector`, and `size_t`.
- No external CMake types beyond the local token definition.

## Integration Points
- Downstream parser code consumes `std::vector<cmGeneratorExpressionToken>`.
- Evaluator-tree nodes can retain token-backed character pointers because tokens expose slices of the original input rather than copied strings.

## Risks
- The token structure is non-owning, so misuse after the source string is destroyed will leave dangling pointers.
- Because lexer instances retain flags, repeated tokenization on one instance may expose cumulative state rather than per-input state if callers assume otherwise.

## Test/Build Signals
- Header-level tests should validate token-kind expectations and the `GetSawGeneratorExpression()` contract.
- The small dependency footprint makes this component easy to isolate in parser or unit tests.
