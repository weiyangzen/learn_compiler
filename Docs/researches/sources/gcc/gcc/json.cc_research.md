# Research: sources/gcc/gcc/json.cc

## Purpose
`json.cc` implements GCC's JSON DOM behavior: string escaping, pointer-token rendering, value comparison, pretty-printing, cloning, ownership management for objects and arrays, and selftests for the JSON tree layer.

## Important APIs/Data Structures
- `print_escaped_json_string` centralizes output escaping for JSON string emission.
- `json::pointer::token` stores how a value is reached from its parent:
  - root marker,
  - object member name,
  - array index.
  Its `print` method emits RFC 6901 escaped reference-token text.
- `json::value` methods implemented here include `dump`, debug `dump()`, `compare`, and `print_pointer`.
- `json::object` implementation covers destructor cleanup, deterministic `print`, `clone`, `set`, `get`, typed setters, and `compare`.
- `json::array` implementation covers destructor cleanup, `print`, `clone`, `append`, and `append_string`.
- Scalar subclasses implement printing and cloning:
  - `float_number`
  - `integer_number`
  - `string`
  - `literal`

## Control Flow
- Object and array mutation set each child node's `m_pointer_token`, so pointer ancestry is built incrementally at construction time rather than reconstructed later.
- `value::print_pointer` walks parent links through `m_pointer_token`, reverses that ancestry, and emits a JSON Pointer path for the current node.
- `value::compare` establishes a deterministic total order:
  - compare by kind first,
  - then by key/value structure for objects,
  - element-by-element for arrays,
  - payload comparison for scalars.
- `object::print` and `array::print` emit either compact or formatted JSON while preserving insertion order for object keys.
- Destructors for `object` and `array` recursively free owned child values.

## Dependencies
- Depends on `json.h` for type declarations and on `pretty-print.h` for rendering.
- Uses GCC allocation helpers like `xstrdup` and GCC containers like `auto_vec`.
- Uses `math.h` for float handling indirectly through comparison/printing context.
- Includes `selftest.h` and contains broad `CHECKING_P` tests.

## Integration Points
- Supplies the concrete behavior behind the class declarations in `json.h`.
- Works directly with `json-parsing.cc`, which constructs these node types and relies on printing, ownership, and pointer-token maintenance.
- `print_pointer` and `pointer::token` integrate with JSON Pointer diagnostics in `json-pointer-parsing.cc`.
- `value::compare` enables use of JSON values in ordering-sensitive contexts such as maps or uniqueness checks elsewhere in GCC.

## Risks
- `value::compare` intentionally does not implement full mathematical equality across integer and float representations, and float comparison is bytewise rather than semantic.
- Object key storage duplicates strings and stores ordering separately from the map, so consistency relies on `object::set` maintaining both structures correctly.
- Pointer ancestry is mutable state embedded in each node; if nodes are reparented manually outside these helpers, pointer output can become stale.
- String escaping prints embedded NUL as `\\0`, which is a GCC choice rather than standard JSON `\\u0000` formatting.

## Test/Build Signals
- Extensive selftests cover getters, printing, arrays, objects, typed setters, cloning-style behavior, comparisons, pointer printing, and C-string semantics.
- The file is foundational: parser, diagnostics, and any JSON-emitting subsystem depend on its printing and memory-management correctness.
