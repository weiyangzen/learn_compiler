## `sources/lttng-tools/src/vendor/nlohmann/json.hpp`

**Purpose:** This chunk is the tail of vendored `nlohmann::json`, covering JSON Patch application, JSON Patch diff generation, JSON Merge Patch, nonmember conveniences, STL integration, string literals, and macro cleanup.

**Important symbols/configuration:**
- `basic_json::diff(source, target, path)`: builds RFC 6902-style patch arrays using `add`, `remove`, and `replace`.
- JSON Patch handling supports `add`, `remove`, `replace`, `move`, `copy`, `test`, and rejects invalid operations with `parse_error`.
- `merge_patch(const basic_json& apply_patch)`: implements JSON Merge Patch semantics: object keys with `null` erase existing keys; non-object patches replace the whole value.
- `nlohmann::to_string(j)`: returns `j.dump()`.
- `std::hash<nlohmann::basic_json<...>>`: delegates to `nlohmann::detail::hash`.
- `std::less<nlohmann::detail::value_t>`: orders JSON internal type tags via `detail::operator<`.
- `operator "" _json`: parses string literal JSON into `nlohmann::json`.
- `operator "" _json_pointer`: constructs a JSON pointer from a string literal.
- Cleanup undefines many `JSON_*`, `JSON_HEDLEY_*`, and `NLOHMANN_*` macros to avoid leaking implementation macros after inclusion.

**Dependencies visible in chunk:**
- Uses `json_pointer`, `parse_error`, `other_error`, `out_of_range`, `value_t`, `object`, `difference_type`, and `detail::escape`.
- Relies on exception abstraction macros: `JSON_THROW`, `JSON_TRY`, `JSON_INTERNAL_CATCH`.
- Relies on compiler/attribute abstraction macros from Hedley until the final cleanup.
- Extends `namespace std` for permitted specializations and, for pre-C++20, `swap`.

**Integration role:** This is header-only vendor infrastructure used by code that needs JSON parsing, serialization, JSON pointer addressing, JSON patching, merge patching, hashing, and literal syntax. Because it is vendored under `src/vendor`, repository code likely consumes it as a bundled third-party dependency rather than through a system package, but this chunk alone does not show include sites.

**Risks:**
- Patch operations mutate a copied `result` and throw on malformed operations, missing mandatory members, missing paths for `replace`/`move`/`copy`, and failed `test`.
- `diff()` is recursive and may be expensive or deep-stack-sensitive for large nested JSON values.
- Array diffing is simple positional comparison; it does not compute minimal edit scripts.
- User-defined literals parse at runtime and can throw if the literal is invalid JSON or an invalid pointer.
- Since this is vendored third-party code, local modification would increase maintenance burden and complicate future upgrades.
- Macro cleanup is important; removing it could pollute downstream translation units.

**Study notes:**
- JSON Patch `move` is implemented as `at(from)` copy, then remove, then add.
- JSON Patch `copy` reads with `at(from)` and then adds the copied value.
- JSON Patch `test` catches `out_of_range` and treats it as test failure, then throws `other_error` 501.
- `diff()` emits a full `replace` when source and target types differ.
- Object key paths are escaped with `detail::escape()` before inclusion in JSON pointer paths.
- Merge Patch differs from JSON Patch: it is applied directly to `*this`, treats `null` object members as deletes, and replaces non-object targets wholesale.
