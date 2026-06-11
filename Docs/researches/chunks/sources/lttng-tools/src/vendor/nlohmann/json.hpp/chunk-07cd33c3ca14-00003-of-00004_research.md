## `sources/lttng-tools/src/vendor/nlohmann/json.hpp`

This chunk is a partial view of the vendored single-header `nlohmann::json` implementation. It covers binary serialization helpers, floating-point-to-string conversion, JSON text serialization, ordered object storage, and a large part of `basic_json` construction, access, mutation, comparison, and binary format APIs.

**Purpose:** provide the core JSON value type and serializers used by dependent code without requiring an external nlohmann/json install. The visible code supports JSON text output plus BSON, CBOR, MessagePack, and UBJSON conversion paths.

**Important symbols and configuration:**

- `detail::binary_writer<BasicJsonType, CharType>` writes BSON/CBOR/MsgPack/UBJSON encodings.
  - BSON helpers include `calc_bson_*_size()`, `write_bson_integer()`, `write_bson_unsigned()`, `write_bson_array()`, `write_bson_binary()`, `write_bson_object()`, and `write_bson_element()`.
  - UBJSON helpers choose compact numeric prefixes via `write_number_with_ubjson_prefix()` and `ubjson_prefix()`.
  - `write_number<NumberType, OutputIsLittleEndian>()` handles endian conversion before writing binary numbers.
- `detail::dtoa_impl` implements Grisu2 floating-point formatting.
  - Key types/functions: `diyfp`, `boundaries`, `compute_boundaries()`, `cached_power`, `get_cached_power_for_binary_exponent()`, `grisu2_digit_gen()`, `grisu2()`, `append_exponent()`, `format_buffer()`, and `detail::to_chars()`.
- `detail::serializer<BasicJsonType>` emits JSON text.
  - `dump()` recursively serializes objects, arrays, strings, binary values, booleans, integers, floats, null, and discarded values.
  - `dump_escaped()` validates/escapes UTF-8 and supports `error_handler_t::{strict, replace, ignore}`.
  - `dump_integer()` uses a precomputed `digits_to_99` table.
  - `dump_float()` writes non-finite values as `null`; IEEE single/double use Grisu2, otherwise `snprintf`.
- `nlohmann::ordered_map` is a vector-backed map-like container preserving insertion order.
- `nlohmann::basic_json` stores JSON values and exposes constructors, type inspection, accessors, iterators, modifiers, comparisons, text serialization, parsing entry points, binary format APIs, JSON pointer access, flatten/unflatten, and the start of JSON Patch support.
- Compile/config macros visible here include `JSON_HAS_CPP_17`, `JSON_HAS_CPP_14`, `JSON_DIAGNOSTICS`, `JSON_NO_IO`, `JSON_HEDLEY_*`, `JSON_THROW`, `JSON_ASSERT`, and version macros used by `basic_json::meta()`.

**Dependencies:** this chunk uses standard C++ headers and facilities including containers, iterators, allocators, type traits, locale, streams, `snprintf`, `memcpy`, `memmove`, numeric limits, and math predicates. It depends heavily on other nlohmann internals defined elsewhere in the same header, such as `value_t`, `parser`, `binary_reader`, `json_pointer`, `json_sax`, `input_adapter`, `output_adapter`, exception classes, SAX DOM parser, and template meta helpers.

**Integration role:** this file is a vendored third-party header providing JSON infrastructure to the repository. The visible APIs are public-facing enough that local code may call `json::parse()`, `dump()`, `to_cbor()`, `from_bson()`, `operator[]`, `at()`, `get<T>()`, `contains()`, `update()`, and related functions directly. Binary writer/reader paths are relevant for ABI/binary-tooling study because they define byte order, integer width selection, binary subtype representation, and format-specific numeric encodings.

**Risks and edge cases:**

- BSON size calculations cast document sizes to `std::int32_t`; very large objects/arrays/binaries may overflow before or during serialization.
- BSON unsigned integers above `int64_t::max()` throw `out_of_range`.
- `write_number()` uses host-endianness detection and byte reversal; binary compatibility depends on correct `little_endianness()` behavior from earlier code.
- `dump_escaped()` is security-sensitive: strict mode throws on invalid or incomplete UTF-8, while replace/ignore can alter data.
- `ordered_map` is linear for lookup/insert/erase and uses placement-new tricks because keys are `const`; iterator invalidation and exception behavior deserve care.
- `basic_json::json_value` manually owns heap allocations for objects, arrays, strings, and binary values. The destructor flattens nested arrays/objects to avoid recursive destruction, which is important for deeply nested inputs.
- Numeric comparisons between signed and unsigned values use casts that can be surprising for out-of-range values.
- Non-finite floating-point JSON serialization emits `null`, not a string or nonstandard token.
- Public stream operators are conditionally compiled behind `JSON_NO_IO`.

**Study notes:**

- Treat this as vendored library code first: local modifications should be avoided unless there is a clear security, portability, or integration reason.
- For binary-format debugging, start with `basic_json::to_*()` / `from_*()` and follow into `binary_writer` / `binary_reader`.
- For text output differences, inspect `serializer::dump()`, `dump_escaped()`, and `dump_float()`.
- For memory lifetime issues, focus on `basic_json::json_value`, `create()`, copy/move constructors, assignment, and `destroy()`.
- For object ordering behavior, check whether the repository uses default `json` or `ordered_json`/`ordered_map`, since semantics differ for key iteration order.
