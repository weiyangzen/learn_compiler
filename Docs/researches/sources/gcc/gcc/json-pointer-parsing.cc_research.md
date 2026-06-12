# Research: sources/gcc/gcc/json-pointer-parsing.cc

## Purpose
`json-pointer-parsing.cc` implements RFC 6901 JSON Pointer resolution for GCC's in-memory JSON DOM. Given a pointer string and a root `json::value`, it walks the tree and returns the addressed node or a formatted error.

## Important APIs/Data Structures
- Internal `class json_pointer_parser` encapsulates parsing and traversal.
- Public API is `json::pointer::parse_utf8_string(const char *, const json::value *)`.
- `json::pointer::parser_result_t` returns either a borrowed `const json::value *` or `std::unique_ptr<json::pointer::error>`.
- `make_error` builds rich error payloads using `pretty_print_token_buffer`.
- `parse_array_index` validates RFC-style decimal array indexes and converts them to `size_t`.

## Control Flow
- `parse_utf8_string` iterates through the pointer text token by token. Each token must begin with `/`; otherwise the function returns a malformed-pointer error immediately.
- Inside each reference token, `~0` is decoded to `~` and `~1` to `/`. Any other `~X` sequence is rejected with an explicit diagnostic.
- After decoding one token, the resolver switches on `cur_val->get_kind()`:
  - for `JSON_OBJECT`, it looks up a member by decoded token text;
  - for `JSON_ARRAY`, it parses the token as an array index and bounds-checks it;
  - for scalar values and literals, it reports that traversal expected an object or array.
- Traversal continues until the input string is exhausted, at which point the currently selected node is returned.

## Dependencies
- Includes `json-pointer-parsing.h` and therefore depends on both `json.h` and `json-parsing.h`.
- Uses `pretty-print.h` and `pretty-print-markup-json.h` to build context-aware diagnostics, including quoted JSON Pointer renderings of the current node.
- Includes `selftest.h` and defines pointer-resolution selftests under `CHECKING_P`.

## Integration Points
- Operates directly on the DOM types from `json.h`, especially `json::object::get`, `json::array::size`, and array element access.
- Reuses the generic `json::result` template from `json-parsing.h`.
- Error reporting is designed to fit GCC's pretty-print token infrastructure rather than plain strings, making downstream diagnostics richer.

## Risks
- Results are borrowed pointers into the caller-owned JSON tree; consumers must keep the root alive.
- `parse_array_index` enforces the RFC rule against leading zeroes, which is correct but stricter than some ad hoc pointer implementations.
- Traversal assumes `root_val` is non-null; the file does not add a null-root guard.
- Error formatting depends on pretty-print markup helpers, so failures are more structured but also more coupled to GCC's diagnostic subsystem.

## Test/Build Signals
- In-file selftests validate successful pointer resolution and rendered output from selected nodes.
- The source is small but depends on the JSON DOM interfaces staying stable, especially `get_kind`, object lookup, and array indexing behavior.
