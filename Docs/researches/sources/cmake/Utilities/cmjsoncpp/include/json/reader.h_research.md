# Research: sources/cmake/Utilities/cmjsoncpp/include/json/reader.h

## Purpose
`reader.h` declares JsonCpp's parsing interfaces: the deprecated `Reader`, the modern `CharReader` abstraction and builder, stream-based parsing helpers, and the internal token/error structures that drive JSON decoding.

## Important APIs/Data Structures
- `class Reader` exposes legacy parsing APIs:
  - `parse(...)` overloads for `std::string`, raw char ranges, and `IStream`
  - formatted and structured error retrieval
  - `pushError(...)`
  - `good()`
- `Reader` internals exposed in the declaration include:
  - `TokenType`
  - `Token`
  - `ErrorInfo`
  - stacks/deques for parse state and errors
  - many private helpers such as `readToken`, `readValue`, `readObject`, `readArray`, `decodeString`, and Unicode escape decoding functions.
- `class CharReader` is the modern abstract parser interface with virtual `parse(...)`, structured error retrieval, and nested `Factory`.
- `class CharReaderBuilder` owns a `Json::Value settings_` object and can:
  - create readers,
  - validate settings,
  - expose/update settings by key,
  - install default, strict, or ECMA-404 configuration.
- Free helpers:
  - `parseFromStream(...)`
  - `operator>>(IStream&, Value&)`

## Control Flow
- Legacy `Reader` implements a recursive-descent parser: read tokens, skip optional comments, decode primitives, recurse into arrays/objects, and collect errors with document offsets and line/column resolution.
- `CharReader` abstracts the parser behind a PIMPL-like `Impl`, allowing stable public API while hiding implementation details.
- `CharReaderBuilder` controls parser creation via keyed settings like `collectComments`, `allowTrailingCommas`, `stackLimit`, `rejectDupKeys`, `allowSpecialFloats`, and `skipBom`.
- `parseFromStream` consumes an entire stream, then parses the buffered content through a factory-created `CharReader`.

## Dependencies
- Includes `json_features.h` and `value.h`, plus standard containers and stream headers.
- Uses `JSONCPP_DEPRECATED` macros and `JSON_API` visibility from `config.h` transitively.

## Integration Points
- Parsing produces `Json::Value` trees declared in `value.h`.
- Error offsets integrate with `Value` source-offset APIs, allowing semantic errors to refer back to parsed locations.
- Writer and parser configuration overlap through settings names like comment handling and dropped null placeholders.
- Stream extraction operator provides idiomatic C++ integration for `IStream` consumers.

## Risks
- The deprecated `Reader` remains large and stateful, which increases maintenance burden relative to the builder-based API.
- Parser permissiveness is heavily configuration-driven; inconsistent defaults between `Reader`, `Features`, and `CharReaderBuilder` can surprise callers.
- `stackLimit` and duplicate-key handling are explicitly security- and correctness-relevant settings, so regressions here can become denial-of-service or data-quality issues.

## Test/Build Signals
- The header comments call out `stackLimit` as a security issue, indicating deep-nesting tests are important.
- Structured errors include byte offsets rather than codepoint positions, so tests should validate offset semantics on UTF-8 input.
- There is a clear migration path away from `Reader`, suggesting build/test coverage should keep legacy compatibility while preferring `CharReaderBuilder` in new code.
