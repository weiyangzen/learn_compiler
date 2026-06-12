# Research: sources/gcc/gcc/json-parsing.cc

## Purpose
`json-parsing.cc` implements GCC's UTF-8 JSON lexer and recursive-descent parser. It turns a buffer into a `json::value` tree, optionally records source ranges for parsed nodes, and provides detailed parse errors instead of crashing on malformed input.

## Important APIs/Data Structures
- `enum token_id` and `struct token` define the lexer token stream, including punctuation, literals, strings, integer numbers, float numbers, EOF, and error tokens.
- `class lexer` owns the decoded Unicode buffer, single-token lookahead, line/column tracking, and comment support. Core methods are `add_utf8`, `peek`, `consume`, `lex_token`, `lex_string`, and `lex_number`.
- `class parser` wraps the lexer and exposes `parse_value`, `parse_object`, `parse_array`, `require`, `require_one_of`, and `require_eof`.
- `json::parse_utf8_string(...)` is the public entry point. It constructs a `parser`, feeds UTF-8, parses one root value, then requires EOF.
- `location_map::point` and `location_map::range` are consumed here through `maybe_record_range`, so every constructed node can be mapped back to source positions when the caller supplies a location map.

## Control Flow
- Parsing begins in `json::parse_utf8_string`, which feeds the buffer to `parser::add_utf8`, calls `parse_value(0)`, and rejects trailing tokens with `require_eof`.
- `parser::parse_value` dispatches by lookahead token kind. Objects and arrays recurse; primitives are constructed directly from token payloads.
- `parse_object` consumes `{`, reads string keys, requires `:`, parses child values, and then requires either `,` or `}`. Duplicate keys are accepted because insertion delegates to `json::object::set` without uniqueness enforcement here.
- `parse_array` mirrors object parsing for `[` ... `]`, repeatedly parsing child values separated by commas.
- Recursion is depth-limited to `MAX_DEPTH = 100` to avoid stack overflow on hostile nesting.
- The lexer skips whitespace, optionally treats `//` and `/* ... */` as comments, tokenizes strings with escape handling, tokenizes numbers with optional fractional and exponent parts, and converts collected Unicode code points back to UTF-8 strings.
- Error paths produce `json::error` with a precise `location_map::range`, either from lexer-local failures like bad escape sequences or parser-level expectation failures like missing commas.

## Dependencies
- Depends on `json-parsing.h` for result/error/location types and on `json.h` transitively for value classes.
- Uses GCC infrastructure from `system.h`, `coretypes.h`, `pretty-print.h`, `math.h`, and allocation helpers such as `xstrdup`, `xasprintf`, and `xvasprintf`.
- Uses `pow` for exponent handling in numeric parsing.
- Includes `selftest.h` and contains a large `#if CHECKING_P` selftest block.

## Integration Points
- Produces `json::object`, `json::array`, `json::string`, `json::integer_number`, `json::float_number`, and `json::literal` instances defined in `json.cc`/`json.h`.
- Calls `location_map::record_range_for_value` and `on_finished_parsing`, making location tracking pluggable.
- The optional comment mode is an extension point for GCC consumers that want JSON-like inputs with C/C++ comments.
- Public overloads accept either `(size_t, const char*)` or NUL-terminated strings, which makes the parser usable for both embedded buffers and ordinary C strings.

## Risks
- Numeric parsing uses `double` as the accumulation format and only later classifies results as integer versus float; large integers can lose precision before they become `long`.
- Depth limiting avoids stack overflow but hard-rejects deeply nested valid JSON.
- The lexer decodes `\\uXXXX` into a single code point and does not appear to combine surrogate pairs, so non-BMP escapes may not round-trip correctly.
- Duplicate object keys are silently accepted, leaving final semantics to `json::object::set`.
- Comment handling is intentionally non-standard JSON and could create interoperability surprises if enabled broadly.

## Test/Build Signals
- Strong selftest coverage exists in-file under `CHECKING_P`, covering lexing, supported and unsupported comments, strings, numbers, arrays, objects, literals, location ranges, escaping, and representative error cases.
- The file has a narrow public surface: successful builds must compile both the parser implementation and its selftests against `json.h` and GCC's pretty-print/allocation infrastructure.
