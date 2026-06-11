# Research: sources/bpf-next/tools/lib/bpf/hashmap.h

Source group: `group-004426-c2070cc53dfd`
Grouped report: `Docs/researches/groups/group-004426-c2070cc53dfd_research.md`

## `sources/bpf-next/tools/lib/bpf/hashmap.h`
- Purpose: defines the public generic hashmap API, hashing helpers, entry/map structs, insertion strategies, and iteration macros.
- Important symbols/configuration: `hash_bits()` performs multiplicative hashing and upper-bit extraction; `str_hash()` is the built-in C-string hash; `struct hashmap_entry` stores keys/values as `long` or pointer unions; `enum hashmap_insert_strategy` defines add/set/update/append semantics. The macro API (`hashmap__add`, `hashmap__set`, `hashmap__find`, iteration helpers) hides the raw `long`-typed core.
- Dependencies/integration: designed so callers can store either pointer-like or integer-like keys/values while getting compile-time size checks through `hashmap_cast_ptr`. Iteration macros expose raw entries for fast traversal without callbacks.
- Risks: the polymorphic `long`-based API assumes pointers and integer payloads fit in `long`, and `_Static_assert` only checks pointee size, not lifetime/ownership. Consumers must choose between `key` and `pkey` / `value` and `pvalue` consistently. No thread-safety or iterator invalidation guarantees beyond the explicit `_safe` variants.
- Study notes: the header explains the intended usage model better than the `.c` file. The key abstraction is “typed at the macro boundary, untyped in the implementation,” which keeps the runtime code simple while still catching some misuse at compile time.
