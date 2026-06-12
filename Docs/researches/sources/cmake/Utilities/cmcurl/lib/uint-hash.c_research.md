# Research: sources/cmake/Utilities/cmcurl/lib/uint-hash.c

## Purpose
Implements a simple chained hash table keyed by `uint32_t`, with optional entry destructors and visitor traversal. It is a lightweight internal container rather than a general-purpose rehashing map.

## Important APIs/data structures
- `struct uint_hash_entry`: singly linked bucket node with `id`, `value`, and `next`.
- `struct uint_hash` from the header contains:
  - `table` of bucket heads
  - destructor callback `dtor`
  - fixed slot count `slots`
  - element count `size`
  - debug init marker
- Public APIs:
  - `Curl_uint32_hash_init()`
  - `Curl_uint32_hash_destroy()`
  - `Curl_uint32_hash_set()`
  - `Curl_uint32_hash_remove()`
  - `Curl_uint32_hash_get()`
  - `Curl_uint32_hash_count()`
  - `Curl_uint32_hash_visit()`
- Internal helpers:
  - `uint32_hash_hash()`: bucket index via modulo
  - `uint32_hash_mk_entry()`
  - `uint32_hash_entry_clear()` / `destroy()`
  - link/unlink helpers for bucket lists
  - `uint_hash_clear()` exported to unit tests

## Control flow
Initialization records the slot count and destructor but defers bucket-array allocation until the first successful `set()`. `Curl_uint32_hash_set()` allocates the table lazily, then scans the target bucket:
- If the key already exists, it clears the previous value with the destructor and overwrites the pointer.
- Otherwise it allocates a new entry and prepends it to the bucket list.

Removal scans only the computed bucket, unlinks a matching entry, invokes the destructor if present, and frees the node. Lookup follows the same bucket-local chain. `Curl_uint32_hash_visit()` iterates every slot and calls a visitor until it returns `false`.

`Curl_uint32_hash_destroy()` clears every bucket through `uint_hash_clear()` and frees the bucket table, but it does not zero the full struct beyond setting `slots = 0`.

## Dependencies
- Includes `curl_setup.h` and `uint-hash.h`.
- Uses curl allocation helpers and debug assertions.

## Integration points
- Provides an internal container for subsystems that want pointer values indexed by 32-bit IDs without needing ordered iteration.
- Destructor callback lets callers own pointed-to resources while the hash table handles lifecycle hooks.

## Risks
- Bucket count is fixed after initialization; there is no rehashing, so caller-chosen `slots` strongly affects collision behavior.
- `init()` only records configuration and does not allocate memory. Callers must handle `set()` returning `FALSE` on first-use allocation failure.
- Visitor traversal stops on callback `false`, which is useful but means partial walks are normal and must be accounted for by callers.

## Test/build signals
- Debug builds stamp `CURL_UINT32_HASHINIT` and assert initialization before use.
- Declares `uint_hash_clear` as `@unittest 1616`.
