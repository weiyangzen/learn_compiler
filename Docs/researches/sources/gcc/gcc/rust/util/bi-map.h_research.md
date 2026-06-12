# Research: sources/gcc/gcc/rust/util/bi-map.h

## Purpose
This header provides a minimal bidirectional map wrapper, `BiMap<K, V>`, built on two `std::unordered_map`s. It is designed for read-only two-way lookup after one-time construction from an existing forward map.

## Important APIs/Data Structures
- `template <typename K, typename V> class BiMap`
  - Constructor `BiMap(std::unordered_map<K, V> &&original)`: moves in the forward map and constructs a reverse map by iterating entries and inserting `value -> key`.
  - `lookup(const K &key) const`: forward lookup returning `tl::optional<const V &>`.
  - `lookup(const V &key) const`: reverse lookup returning `tl::optional<const K &>`.
- Internal storage:
  - `std::unordered_map<K, V> map`
  - `std::unordered_map<V, K> rmap`

## Control Flow
Construction is eager: the reverse map is populated immediately from the moved-in forward map. Runtime usage is then simple hash lookup against either map, returning `tl::nullopt` on misses and a reference-wrapping optional on hits.

## Dependencies
- `rust-system.h`: supplies standard-library imports and project-wide environment setup.
- `optional.h`: provides `tl::optional` and `tl::nullopt`.
- Requires `K` and `V` to both be hashable and equality-comparable because each appears as a key in an `unordered_map`.

## Integration Points
- Suitable anywhere the frontend needs cheap reverse lookup without maintaining two maps manually.
- The optional-by-reference return style avoids copying values, which fits lookup-heavy metadata tables.
- Because the class only exposes lookup and no mutation, it is best integrated as an immutable utility object.

## Risks
- Reverse-map construction assumes values are unique. If the original forward map contains duplicate values, later inserts into `rmap` will silently keep only one key association.
- The API returns `const` references inside `tl::optional`; callers must not outlive the `BiMap`.
- There is no insertion, deletion, or consistency repair after construction, so it is not suitable for mutable bidirectional state.
- Overloaded `lookup` methods rely on `K` and `V` being distinguishable enough for overload resolution.

## Test/Build Signals
- Include guard is `BIMAP_H`.
- The implementation is header-only and compact, so build failures would mostly come from unsupported key/value types or missing `tl::optional` support.
- The absence of mutation APIs suggests tests should focus on constructor correctness, forward lookup, reverse lookup, and duplicate-value behavior.
