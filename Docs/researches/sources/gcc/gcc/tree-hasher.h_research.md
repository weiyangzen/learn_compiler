# Research: sources/gcc/gcc/tree-hasher.h

## Purpose
This header defines a small integer-to-tree hash-table helper used by GCC code that wants to map a numeric UID to a tree pointer. It packages the storage record, hashing/equality policy, and empty/deleted sentinels for GCC’s open-addressing `hash_table` template.

## Important APIs/Data Structures
- `int_tree_map`
  - `unsigned int uid`
  - `tree to`
- `int_tree_hasher`
  - `hash` returns `uid`
  - `equal` compares `uid`
  - `is_deleted`, `mark_deleted`
  - `is_empty`, `mark_empty`
  - `empty_zero_p = true`
  - `remove` is a no-op
- `typedef hash_table<int_tree_hasher> int_tree_htab_type`

## Control Flow
- A client stores `int_tree_map` records in `int_tree_htab_type`.
- Hash-table operations use `uid` as both the hash and the equality discriminator.
- Empty entries are represented by `to == NULL`.
- Deleted entries are represented by the sentinel `reinterpret_cast<tree>(0x1)`.

## Dependencies
- Requires GCC `hash_table` infrastructure and the `tree` type from the surrounding include context.

## Integration Points
- Useful in passes that assign stable integer IDs and need a compact lookup table back to tree nodes.
- The trait is header-only, so callers incur no separate link dependency.

## Risks
- Sentinel encoding consumes special pseudo-pointer values; code using this table must never treat `NULL` or `reinterpret_cast<tree>(1)` as legitimate payloads.
- Equality ignores the `to` field entirely, so duplicate `uid` values overwrite or alias logically even if they point at different trees.
- `hash` returns the raw UID with no mixing, which is fine for well-distributed IDs but poor for clustered sequences in some table sizes.

## Test/Build Signals
- Build signal: compilation of `hash_table<int_tree_hasher>` users validates that the trait fulfills GCC’s hash-table concept requirements.
- Runtime signal: consistent insert/lookup/delete behavior around UID keys, especially after tombstone reuse, indicates the sentinel and equality logic are working.
