# Research: sources/gcc/gcc/hash-map-traits.h

## Purpose
Defines trait adapters that let `hash_map` store key/value pairs on top of the generic `hash_table` machinery. It covers the common case where the key type can encode empty/deleted sentinels and the fallback case where sentinel state must live in the value instead.

## Important APIs/data structures
- `simple_hashmap_traits<H, Value>`: uses key traits `H` for hashing, equality, and empty/deleted bookkeeping while explicitly destroying the value on removal.
- `simple_cache_map_traits<H, Value>`: same as `simple_hashmap_traits` but sets `maybe_mx = false` so GC marking can treat entries as cache-like.
- `unbounded_hashmap_traits<Key, Value>`: for keys that have no spare sentinel values; uses `Value`'s default hash traits to encode empty/deleted state in `m_value`.
- Alias `unbounded_int_hashmap_traits<Key, Value>`.

## Control flow
All operations are inline adapters. `hash` and `equal_keys` forward to the key traits, `remove` tears down key/value state according to the chosen trait model, and `is_empty`/`is_deleted`/mark helpers decide whether slot state is keyed off `m_key` or `m_value`.

## Dependencies
- Includes `hash-traits.h`.
- Depends on `default_hash_traits<Value>` and on `hash_map`'s internal `hash_entry` layout having `m_key` and `m_value` members.

## Integration points
- Used directly as the traits parameter for `hash_map`.
- `simple_hashmap_traits` is the default pattern for maps with pointer, integer, string, or pair-like keys.
- `unbounded_hashmap_traits` is the escape hatch for keys whose full domain is live and cannot reserve empty/deleted sentinels.

## Risks
- The adapters assume the underlying `hash_entry` has stable field names and lifetime semantics; layout changes in `hash_map` would require matching edits here.
- `remove` explicitly calls `entry.m_value.~Value()`, so mismatched trait choices can easily cause double-destruction or leaks.
- `unbounded_hashmap_traits` shifts sentinel responsibility to `Value`, which can be surprising if the value type does not naturally have spare marker states.

## Test/build signals
- No direct tests in this file, but it is exercised by `hash-map-tests.cc`, especially the `simple_hashmap_traits` nonzero-empty-key case.
- Compile-time template instantiation is the main build signal; mistakes usually surface as trait-method or lifetime mismatches.
