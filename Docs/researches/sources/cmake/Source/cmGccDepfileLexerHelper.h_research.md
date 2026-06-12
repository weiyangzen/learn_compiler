# Research: sources/cmake/Source/cmGccDepfileLexerHelper.h

## Purpose
Declares the helper class used as lexer-side mutable state when parsing GCC-style depfiles.

## Important APIs/Data Structures
- Public API: `readFile` to parse a depfile and `extractContent` to move out the resulting `cmGccDepfileContent`.
- Lexer callback methods expose a narrow imperative interface that the generated lexer can call as it recognizes tokens.
- Internal state consists of `Content` plus the `HelperState` enum with `Rule`, `Dependency`, and `Failed` states.

## Control Flow
- The class is designed around a single parse session: read a file, let the lexer push rule/path events into the helper, then move the completed content out with `extractContent`.
- `sanitizeContent` is intentionally private so all consumers get normalized output rather than raw lexer fragments.

## Dependencies
- Uses `cmGccDepfileReaderTypes.h` for the output shape.
- Defines `YY_EXTRA_TYPE` as `cmGccDepfileLexerHelper*` to bind the generated lexer to the helper instance.

## Integration Points
- Pairs directly with the generated depfile lexer and indirectly with the higher-level depfile reader wrapper.
- Encapsulates the mutation protocol so parser consumers do not need to know lexer token details.

## Risks
- The interface is tightly coupled to lexer tokenization behavior; adding new lexer productions requires corresponding helper-state updates.
- `extractContent` is move-only by design, so accidental reuse after move would be a caller bug.

## Test/Build Signals
- Build verification focuses on generated lexer compatibility with `YY_EXTRA_TYPE` and callback signatures.
- Behavioral tests should target the implementation path through `readFile`.
