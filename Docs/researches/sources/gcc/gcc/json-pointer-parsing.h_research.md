# Research: sources/gcc/gcc/json-pointer-parsing.h

## Purpose
`json-pointer-parsing.h` declares the public JSON Pointer parsing interface layered on top of GCC's JSON DOM and error/result infrastructure.

## Important APIs/Data Structures
- Namespace `json::pointer` isolates pointer-specific parsing from general JSON parsing.
- `class error` wraps a `pretty_print_token_buffer`, allowing pointer parse failures to preserve tokenized diagnostic output instead of flattening everything to a raw string.
- `typedef parser_result_t` specializes `result` as either:
  - a borrowed `const json::value *`, or
  - an owned `std::unique_ptr<json::pointer::error>`.
- `parse_utf8_string(const char *utf8_json_pointer, const json::value *root_val)` is the sole public entry point.

## Control Flow
- The header defines no traversal logic, but its API shape makes two important control-flow choices explicit:
  - resolution returns a borrowed pointer into an existing tree rather than building a new value;
  - failures are reported through the same `result` pattern used by the main JSON parser.

## Dependencies
- Includes `json.h` for the DOM type hierarchy.
- Includes `json-parsing.h` for the generic `result` template.
- Includes `pretty-print-token-buffer.h` for structured diagnostic storage.

## Integration Points
- Implemented by `json-pointer-parsing.cc`.
- Intended to be used after a caller has already obtained a root `json::value`, often from `json::parse_utf8_string`.
- The shared `result` template means callers can handle JSON parse results and JSON Pointer resolution results with the same success/error convention.

## Risks
- Borrowed-result semantics require callers to manage lifetime carefully.
- The `error` type exposes its token buffer directly as `m_tokens`, which is simple but not strongly encapsulated.
- Because the API accepts raw `const char *`, callers are responsible for NUL-terminated input.

## Test/Build Signals
- The header is lightweight and is exercised indirectly by the implementation's selftests.
- Build success depends on the availability of the JSON DOM headers and GCC pretty-print token buffer support.
