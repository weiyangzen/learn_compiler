# Research: sources/gcc/gcc/ordered-hash-map.h

## Purpose
`ordered-hash-map.h` defines `ordered_hash_map`, a type-safe wrapper around GCC's `hash_map` that preserves original insertion order during iteration. It is designed for POD-like keys, supports updates and removals, and exposes a lightweight iterator that skips deleted entries while iterating in insertion order.

## Important APIs/data structures
- Template declaration:
  - Primary template: `ordered_hash_map<KeyId, Value, Traits>`
  - Two-argument convenience form: `ordered_hash_map<Key, Value, Traits = simple_hashmap_traits<...>>`
- Core methods:
  - Default constructor
  - Copy constructor
  - `bool put(const Key&, const Value&)`
  - `Value *get(const Key&)`
  - `Value &get_or_insert(const Key&, bool *existed = NULL)`
  - `void remove(const Key&)`
  - `size_t elements() const`
  - `void empty()`
  - `iterator begin() const`
  - `iterator end() const`
- Internal storage:
  - `m_map`: primary `hash_map<KeyId, Value, Traits>` for key/value storage.
  - `m_keys`: `auto_vec<Key>` recording first-insertion order.
  - `m_key_index`: `hash_map<KeyId, int>` recording each key's permanent index in `m_keys`.
- `iterator`:
  - Holds a reference to the parent map and an index into `m_keys`.
  - `operator++` advances until a valid non-deleted element or one-past-end.
  - `reference_pair` exposes `first` and `second` by reference and can convert to `std::pair`.
  - `valid_index_p` treats one-past-end as valid and filters out deleted keys by probing `m_map`.

## Control flow
- Insertion through `put` first delegates to `m_map.put`.
  - If the key is new, it checks `m_key_index`.
  - Only on first-ever insertion does it append the key to `m_keys` and store its index.
  - Updates to existing keys replace the value without changing iteration order.
- `get_or_insert` mirrors that flow but returns a mutable reference from `m_map`, also reporting whether the key already existed.
- `remove` only deletes from `m_map`; it intentionally does not delete from `m_keys` or `m_key_index`.
- Iteration is therefore sparse:
  - `begin()` creates an iterator at index 0 and advances until `valid_index_p()` or `end()`.
  - `operator*` looks up the current key in `m_map` and asserts that the slot exists.
  - `operator++` skips tombstoned positions left behind by `remove`.
- The copy constructor copies `m_map` and `m_key_index`, then explicitly rebuilds `m_keys` by iterating over `other.m_keys`.

## Dependencies
- Depends on GCC container infrastructure that is not included directly in this file but is expected from includers: `hash_map`, `auto_vec`, `FOR_EACH_VEC_ELT`, `gcc_assert`, `simple_hashmap_traits`, and default hash traits.
- Uses `std::pair` in iterator conversion.

## Integration points
- `ordered-hash-map-tests.cc` exercises the public API and documents the intended semantics.
- The class is a drop-in container for GCC code that wants deterministic iteration order without giving up hash-based lookup/update behavior.
- It accepts custom hash traits via `KeyId`/`Traits`, shown by the integer-key test using `int_hash`.

## Risks
- The header explicitly warns that keys must be PODs because `vec<>` populates slots by assignment without full construction semantics.
- There is no `GTY` support, so the container is unsuitable for places that require GCC garbage-collection metadata.
- Deletions do not reclaim entries from `m_keys` or `m_key_index`; long-lived maps with heavy churn can accumulate dead key history and iteration holes.
- `empty()` delegates only to `m_map.empty()` and leaves historical key-order state intact. Subsequent iteration behavior depends on `begin()` skipping stale entries, not on resetting auxiliary storage.
- Assignment is intentionally disabled by a private undeclared/undefined operator=, so copying is constructor-only.
- `operator*` uses `const_cast` to reuse `get`, which is pragmatic but couples iterator dereference to mutable lookup behavior.

## Test/build signals
- The file itself contains design notes at the top describing intended constraints and current limitations.
- Behavioral expectations are validated by the dedicated selftests in `ordered-hash-map-tests.cc`, especially insertion-order preservation, removal skipping, and copy-constructor behavior.
