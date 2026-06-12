# Research: sources/cmake/Utilities/cmjsoncpp/src/lib_json/json_reader.cpp

## Purpose
This file implements JsonCpp's parsing pipeline. It contains the deprecated `Reader` API, the newer internal `OurReader` implementation, the `OurCharReader` adapter, `CharReaderBuilder`, stream parsing helpers, and error formatting logic. Within this vendored CMake tree it is the main entry point for converting JSON text into `Json::Value` trees.

## Important APIs/data structures
- `Json::Features` exposes legacy parser toggles such as comment allowance, strict root enforcement, dropped null placeholders, and numeric object keys.
- `Json::Reader` provides legacy parsing entry points from `std::string`, `std::istream`, and raw buffers. It stores parser state in `begin_`, `end_`, `current_`, `nodes_`, `commentsBefore_`, `errors_`, `lastValue_`, and offset bookkeeping.
- `OurFeatures` extends the feature surface with trailing commas, single quotes, extra-token rejection, duplicate-key rejection, special float handling, BOM skipping, and configurable stack limits.
- `OurReader` is the real modern parser engine. It owns tokenization, recursive descent over objects/arrays, comment capture, duplicate-key policy, and structured error production.
- `Token` and `TokenType` drive the parser state machine. Tokens are not materialized as standalone objects beyond local stack use; they carry pointer ranges into the original buffer.
- `OurCharReader` and `CharReaderBuilder` expose the `CharReader` abstraction expected by public `json/reader.h`.
- `parseFromStream` and `operator>>(IStream&, Value&)` bridge streaming input to the char-buffer parser.

## Control flow
Parsing starts in `Reader::parse` or `CharReader::parse`. Both initialize the input range, clear previous state, push the root `Value*` onto `nodes_`, and invoke `readValue`.

`readValue` performs recursive descent. It first enforces a stack limit, consumes the next non-comment token, assigns any buffered leading comments to the current node, and dispatches by token type:
- object begin -> `readObject`
- array begin -> `readArray`
- number -> `decodeNumber`
- string -> `decodeString`
- literals (`true`, `false`, `null`, and in `OurReader`, `NaN`/`Infinity`) -> construct immediate `Value`

`readObject` and `readArray` are the structural loops. They instantiate object/array payloads, create child references through `currentValue()[name]` or `currentValue()[index]`, push those children onto `nodes_`, recurse into `readValue`, then validate separators and terminators. `OurReader` adds support for trailing commas, duplicate-key rejection, and single-quoted strings according to feature flags.

Tokenization is handled by `readTokenSkippingComments` and `readToken`. `readToken` skips whitespace, records token bounds, recognizes punctuation/literals, delegates into `readString`, `readStringSingleQuote`, `readComment`, and `readNumber`, and marks invalid lexemes as `tokenError`.

Primitive decoding happens in `decodeNumber`, `decodeDouble`, `decodeString`, `decodeUnicodeCodePoint`, and `decodeUnicodeEscapeSequence`. Integer parsing stays in integer storage when possible and falls back to double parsing on overflow or decimal/exponent syntax. String decoding expands backslash escapes and converts `\uXXXX` sequences to UTF-8 with surrogate-pair support.

On failure, `addError`, `addErrorAndRecover`, and `recoverFromError` record token-local diagnostics and attempt delimiter-based resynchronization. After a top-level parse, the parser optionally checks for extra trailing content, attaches trailing comments to the root, and enforces `strictRoot_`.

## Dependencies
- Internal helper header `json_tool.h` supplies `codePointToUTF8`.
- Public JsonCpp headers `json/assertions.h`, `json/reader.h`, and `json/value.h` define core types, exceptions, and `Json::Value` manipulation.
- Standard library usage includes streams, containers, algorithms, numeric limits, string building, and smart pointers.
- This file depends heavily on `json_value.cpp` semantics such as object/array creation through `Value::operator[]`, comment storage via `setComment`, and offset tracking via `setOffsetStart`/`setOffsetLimit`.

## Integration points
- Callers constructing `CharReaderBuilder` receive a configurable `CharReader` backed by `OurReader`.
- Legacy callers still using `Json::Reader` are served by the same file, so this unit preserves backward compatibility alongside the newer builder-driven API.
- `parseFromStream` is the adapter used by stream-oriented callers, including `operator>>`.
- Writer-side and higher-level tooling rely on offsets and comment fields populated here to preserve formatting context and produce richer diagnostics.

## Risks
- The file carries two parallel parser implementations (`Reader` and `OurReader`), which increases maintenance risk and makes feature behavior diverge over time.
- Recursive descent uses `nodes_` and explicit stack-limit checks; deeply nested input still throws runtime errors rather than returning a soft parse failure.
- `parseFromStream` buffers the entire stream into memory, so large inputs are not truly streamed.
- Feature combinations such as dropped null placeholders, trailing commas, special floats, and single quotes intentionally accept non-strict JSON and can surprise code expecting ECMA-404 semantics.
- Duplicate key handling is policy-driven; when `rejectDupKeys_` is disabled, later values overwrite earlier object members through normal `Value` assignment semantics.

## Test/build signals
- The file exposes builder validation through `CharReaderBuilder::validate`, which is a signal that parser settings are expected to be checked by tests or callers.
- `strictMode`, `setDefaults`, and `ecma404Mode` encode three named parser configurations that are likely referenced by upstream tests and compatibility checks.
- Error output is available in both formatted-string and structured forms, which is useful for regression tests that assert exact failure locations.
- No standalone build logic exists in this file; successful compilation depends on the surrounding JsonCpp public headers and `json_value.cpp`.
