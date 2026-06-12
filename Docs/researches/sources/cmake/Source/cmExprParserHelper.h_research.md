# Research: sources/cmake/Source/cmExprParserHelper.h

## Purpose
Declares the helper object that connects the generated expression lexer/parser with CMake-specific storage for results, diagnostics, and arithmetic semantics.

## Important APIs/Data Structures
- `ParserType` is the semantic-value type used by the parser and carries a single `std::int64_t`.
- Public APIs expose parsing (`ParseString`), lexing support (`LexInput`), diagnostics (`Error`, `Warning`, `UnexpectedChar`), result accessors, arithmetic helpers, and overflow helper statics.
- Private state includes `InputBuffer`, `InputBufferPos`, `CurrentLine`, `Verbose`, `Result`, and accumulated error/warning strings.
- Lexer/parser integration macros define `YYSTYPE`, `YY_EXTRA_TYPE`, and `YY_DECL`.

## Control Flow
The header sets up the contract used by generated parser code. The parser writes semantic values using `ParserType`, asks the helper for input through `LexInput`, and records semantic results or failures through the helper’s arithmetic and diagnostic methods.

## Dependencies
- Standard integer and string/vector headers.
- Generated lexer/parser build expecting the `YY*` macro surface declared here.

## Integration Points
This header is the ABI boundary between hand-written C++ and generated flex/bison code. Anything compiling the lexer or parser for CMake expressions needs these typedefs and method signatures to stay stable.

## Risks
- Because lexer/parser macros are defined here, seemingly small signature changes would ripple into generated-code compatibility.
- The helper stores parse state internally, so concurrent use requires separate instances.
- The public arithmetic helpers encode CMake-specific behavior; alternate consumers should not assume ordinary C++ overflow/shift semantics.

## Test/Build Signals
The strongest build signal is successful regeneration/compilation of the lexer and parser against this header. Runtime tests should confirm semantic-value plumbing, getter behavior, and state reset across repeated parses.
