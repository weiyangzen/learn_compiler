# Research: sources/gcc/gcc/json-parsing.h

## Purpose
`json-parsing.h` declares GCC's JSON parsing interface: source-location tracking hooks, parse error representation, a generic success-or-error result wrapper, and the public `parse_utf8_string` entry points.

## Important APIs/Data Structures
- `class location_map` is the abstraction layer for parse-location recording. It defines:
  - `point` with Unicode index, one-based line, and zero-based column.
  - `range` with inclusive start/end points.
  - virtual `record_range_for_value` and `on_finished_parsing`.
- `class simple_location_map` is a concrete implementation backed by `std::map<const json::value *, range>`. It stores ranges keyed by node address and exposes `get_range_for_value`.
- `class error` stores a `location_map::range` plus an owned error message buffer.
- `template <typename ValueType, typename ErrorType> struct result` is a simple tagged-by-null-convention transport for returning either a value or an error.
- `typedef parser_result_t` specializes `result` as `std::unique_ptr<value>` or `std::unique_ptr<error>`.
- Two `parse_utf8_string` overloads form the public parsing API.

## Control Flow
- The header itself contains no parser logic, but it defines the lifecycle contract used by the implementation:
  - callers may pass a `location_map` to receive callbacks as values are parsed;
  - `simple_location_map` records those callbacks into a stable lookup map;
  - callers inspect `parser_result_t` by checking `m_err` versus `m_val`.
- `on_finished_parsing` gives the implementation a finalization hook once parser destruction completes.

## Dependencies
- Includes `json.h`, so the parsing layer is tightly coupled to GCC's JSON DOM types.
- Uses `std::map`, `std::unique_ptr`, `gcc_assert`, and raw C allocation/free conventions expected by the surrounding GCC support headers.

## Integration Points
- `json-parsing.cc` implements the declared `parse_utf8_string` overloads and calls `location_map` hooks.
- Consumers that need positional diagnostics can subclass `location_map`; consumers that only need simple node-to-range lookup can use `simple_location_map`.
- `json-pointer-parsing.h` reuses the generic `result` template from this header for JSON Pointer parsing results.

## Risks
- `simple_location_map` keys by `json::value *`, so ranges are only valid while node identity remains stable; copied/cloned trees need fresh mapping.
- `error` owns a raw `char *` and frees it in the destructor, which matches GCC allocation style but is less robust than fully managed string types.
- `result` has no explicit discriminant; correctness relies on the implementation and callers maintaining the convention that only one of `m_val` or `m_err` is populated.

## Test/Build Signals
- The header exposes a small, stable API surface that is exercised indirectly by `json-parsing.cc` selftests.
- Successful integration requires all users to compile with `json.h` and GCC support headers that provide `gcc_assert`, allocation helpers, and the JSON value hierarchy.
