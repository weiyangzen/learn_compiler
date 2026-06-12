# Research: sources/cmake/Utilities/cmjsoncpp/src/lib_json/json_writer.cpp

## Purpose
This file implements JsonCpp serialization. It provides low-level scalar formatting helpers, string escaping, legacy writer classes (`FastWriter`, `StyledWriter`, `StyledStreamWriter`), the modern `StreamWriter`/`StreamWriterBuilder` stack, and convenience APIs for converting `Json::Value` trees into JSON text or writing them to streams.

## Important APIs/data structures
- Scalar helpers: `valueToString` overloads for integers, unsigned integers, doubles, and booleans.
- String helpers: `doesAnyCharRequireEscaping`, `utf8ToCodepoint`, `toHex16Bit`, `appendRaw`, `appendHex`, and `valueToQuotedStringN`.
- Legacy writer APIs: `FastWriter`, `StyledWriter`, `StyledStreamWriter`, and the abstract `Writer`.
- Modern writer API: `BuiltStyledStreamWriter`, `StreamWriter`, `StreamWriter::Factory`, and `StreamWriterBuilder`.
- `CommentStyle` determines whether comments are emitted.
- `writeString` and `operator<<(OStream&, Value const&)` are public convenience entry points.

## Control flow
Serialization starts in one of the public `write` functions or stream helpers. Each writer eventually dispatches recursively through a `writeValue` method that switches on `Value::type()`:
- null -> `"null"` or configured empty placeholder
- integer/unsigned/double/bool -> `valueToString`
- string -> `getString` plus escaping via `valueToQuotedStringN`
- array -> specialized array formatting loop
- object -> member-name enumeration through `getMemberNames`, then recursive serialization of each child

`FastWriter` prioritizes compact output and stores the whole document in `document_`. `StyledWriter` and `StyledStreamWriter` preserve comments and indentation, compute whether arrays should be single-line or multi-line via `isMultilineArray`, and track child pre-renderings in `childValues_`.

`BuiltStyledStreamWriter` is the builder-driven modern implementation. `StreamWriterBuilder::newStreamWriter` reads settings from a `Json::Value` map, validates textual enum values like `commentStyle` and `precisionType`, derives colon and null formatting symbols, clamps precision to 17, and returns a configured writer instance.

Floating-point formatting uses `jsoncpp_snprintf`, locale correction, optional stripping of trailing zeros, and optional special-float spellings. String escaping either emits UTF-8 directly or converts non-ASCII characters into `\uXXXX` escapes, including surrogate-pair encoding for code points above the BMP.

## Dependencies
- Internal helper header `json_tool.h` provides locale-fixing and integer buffer helpers.
- Public writer/value headers define `Json::Value`, stream abstractions, and builder interfaces.
- Standard library dependencies include iostreams, string streams, containers, `<iomanip>`, numeric helpers, and portability shims for `isfinite`/`isnan`.
- The file depends on `json_value.cpp` for member enumeration, comment accessors, string accessors, and type inspection.

## Integration points
- `Value::toStyledString()` in `json_value.cpp` uses `StreamWriterBuilder` and `writeString` from this file.
- Any CMake component using vendored JsonCpp serialization reaches this implementation through `StreamWriterBuilder`, `FastWriter`, or `operator<<`.
- Parser-retained comments and offsets influence formatted output because the styled writers emit `commentBefore`, `commentAfterOnSameLine`, and `commentAfter`.

## Risks
- There are multiple writer implementations with overlapping behavior, so formatting changes can drift between legacy and builder-based code paths.
- `getMemberNames()` determines object output order; because that comes from the underlying map, serialization order follows key ordering rather than insertion order.
- UTF-8 emission and escaping behavior is configuration-sensitive (`emitUTF8`, `useSpecialFloats`, YAML compatibility, indentation), so subtle setting changes can alter stable output.
- The writer often builds entire strings in memory, especially through `FastWriter`, `StyledWriter`, and `writeString`, which can be expensive for large trees.

## Test/build signals
- `StreamWriterBuilder::validate` and `setDefaults` define the accepted configuration surface and default serialization contract.
- Array multiline heuristics, comment emission, special float spellings, and UTF-8 escaping are all highly visible behaviors suited to snapshot/regression tests.
- No standalone build rules are present here; compilation depends on the surrounding JsonCpp implementation and public headers.
