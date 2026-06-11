## `sources/lttng-tools/src/vendor/nlohmann/json.hpp`

This chunk is the opening portion of vendored **JSON for Modern C++ / nlohmann::json 3.10.5**, a large single-header C++ JSON library. It provides JSON value typing, compiler-portability macros, type traits, conversion machinery, exception types, input adapters, SAX interfaces, and the beginning of lexical analysis.

Purpose and integration role:
- Acts as a vendored, header-only JSON dependency under `sources/lttng-tools/src/vendor`.
- Exposes `nlohmann::json`, `nlohmann::ordered_json`, `basic_json`, `json_pointer`, and `adl_serializer` forward declarations.
- Supplies internal infrastructure used by later parts of the same header: parsing, serialization, binary formats, type conversion, iteration helpers, diagnostics, and compiler feature handling.
- Because this is a single-header amalgamation, many `#include <nlohmann/...>` comments mark sections originally split across upstream files.

Important symbols and configuration:
- Version macros: `NLOHMANN_JSON_VERSION_MAJOR 3`, `MINOR 10`, `PATCH 5`.
- Core type enum: `nlohmann::detail::value_t` with JSON states `null`, `object`, `array`, `string`, `boolean`, integer/unsigned/float numbers, `binary`, and `discarded`.
- `operator<(value_t, value_t)` defines a Python-like ordering for JSON type comparisons.
- Large `JSON_HEDLEY_*` macro block normalizes compiler/version detection, attributes, diagnostics, visibility, `constexpr`, branch prediction, casts, `nodiscard`, `noreturn`, inline controls, and feature checks.
- C++ standard detection macros: `JSON_HAS_CPP_11`, `JSON_HAS_CPP_14`, `JSON_HAS_CPP_17`, `JSON_HAS_CPP_20`.
- Filesystem detection: `JSON_HAS_FILESYSTEM`, `JSON_HAS_EXPERIMENTAL_FILESYSTEM`, with compiler/platform exclusions.
- Exception controls: `JSON_THROW`, `JSON_TRY`, `JSON_CATCH`, `JSON_INTERNAL_CATCH`; if exceptions are disabled or `JSON_NOEXCEPTION` is set, throws become `std::abort()`.
- Optional behavior macros visible here include `JSON_NO_IO`, `JSON_SKIP_UNSUPPORTED_COMPILER_CHECK`, `JSON_ASSERT`, `JSON_TESTS_PRIVATE`, `JSON_USE_IMPLICIT_CONVERSIONS`, and `JSON_DIAGNOSTICS`.
- Serialization helper macros include `NLOHMANN_JSON_SERIALIZE_ENUM`, `NLOHMANN_DEFINE_TYPE_INTRUSIVE`, and `NLOHMANN_DEFINE_TYPE_NON_INTRUSIVE`.

Important implementation areas:
- Metaprogramming utilities implement detection idioms: `void_t`, `detector`, `is_detected`, `detected_t`, `priority_tag`, `identity_tag`, `static_const`, and C++11 fallbacks for `index_sequence`.
- Type traits decide whether user/container types are JSON-compatible: `is_basic_json`, `has_from_json`, `has_to_json`, `is_range`, `is_compatible_object_type`, `is_constructible_array_type`, `is_compatible_integer_type`, etc.
- Exception hierarchy includes `detail::exception`, `parse_error`, `invalid_iterator`, `type_error`, `out_of_range`, and `other_error`; error messages can include JSON Pointer-like diagnostics when `JSON_DIAGNOSTICS` is enabled.
- Conversion functions implement `from_json` and `to_json` for null, booleans, strings, numbers, enums, arrays, objects, tuples/pairs, `std::forward_list`, `std::valarray`, C arrays, maps with non-string keys, binary values, and optionally filesystem paths.
- `byte_container_with_subtype` wraps binary containers and tracks an optional CBOR/BSON-like subtype.
- `detail::hash` recursively hashes JSON values while mixing in the JSON type to distinguish values like `0`, `0U`, `false`, and `null`.
- Input adapters support `FILE*`, `std::istream`, iterator ranges, containers, pointer/length spans, null-terminated byte strings, and wide-character input converted to UTF-8.
- SAX layer defines `json_sax<BasicJsonType>` plus DOM-building implementations: `json_sax_dom_parser`, `json_sax_dom_callback_parser`, and `json_sax_acceptor`.
- Lexer section begins with `lexer_base::token_type`, naming JSON token categories such as literals, strings, numbers, brackets, separators, parse errors, and end-of-input.

Dependencies visible in this chunk:
- Heavy use of the C++ standard library: `<algorithm>`, `<array>`, `<cassert>`, `<clocale>`, `<cmath>`, `<cstddef>`, `<cstdint>`, `<cstdio>`, `<cstdlib>`, `<cstring>`, `<exception>`, `<forward_list>`, `<functional>`, `<initializer_list>`, `<iosfwd>`, `<istream>`, `<iterator>`, `<limits>`, `<map>`, `<memory>`, `<numeric>`, `<stdexcept>`, `<string>`, `<tuple>`, `<type_traits>`, `<unordered_map>`, `<utility>`, `<valarray>`, `<vector>`.
- Optional I/O dependency is controlled by `JSON_NO_IO`.
- Optional filesystem support uses either `<filesystem>` or `<experimental/filesystem>` depending on detection.

Risks and caveats:
- This is vendored third-party code; local edits risk diverging from upstream and complicating security or compatibility updates.
- `JSON_THROW` aborts when exceptions are disabled, so callers must understand build flags around exception support.
- `JSON_DIAGNOSTICS` changes stored parent-pointer behavior and error messages, which can affect memory overhead and possibly ABI/layout.
- Many overloads depend on SFINAE and ADL; user-defined `to_json`/`from_json` functions can change behavior globally for matching types.
- Numeric conversions use `static_cast` in several paths; visible code does not enforce overflow checks for all integer conversions.
- Wide string conversion handles UTF-16/UTF-32 paths manually; malformed surrogate or out-of-range handling appears permissive in this chunk.
- Compiler-support checks reject older Clang/GCC unless `JSON_SKIP_UNSUPPORTED_COMPILER_CHECK` is defined.
- The header specializes `std::tuple_size` and `std::tuple_element` for `iteration_proxy_value`, which is intentional for structured bindings but important for ABI/tooling scans.

Study notes:
- Treat this file as infrastructure, not LTTng-specific logic.
- Start with `value_t`, exception classes, `from_json`/`to_json`, input adapters, and SAX parser classes to understand the library’s control flow.
- Pay attention to macros before reading later chunks; many later functions depend on `JSON_THROW`, `JSON_ASSERT`, `JSON_HEDLEY_*`, and feature-detection macros.
- The chunk ends inside the `lexer` class declaration, so tokenization behavior is only partially visible here.
