# Research: sources/cmake/Utilities/cmcurl/lib/hash.c

## Purpose
Implements curl’s generic chained hash table with lazy table allocation, replace-on-insert behavior, customizable destructors, optional per-element destructors, and iterator support. It is a small reusable container for internal caches and lookup tables.

## Important APIs/Data Structures
- `struct Curl_hash`
- `struct Curl_hash_element`
- `struct Curl_hash_iterator`
- Core APIs:
  - `Curl_hash_init`
  - `Curl_hash_add`
  - `Curl_hash_add2`
  - `Curl_hash_delete`
  - `Curl_hash_pick`
  - `Curl_hash_destroy`
  - `Curl_hash_clean`
  - `Curl_hash_clean_with_criterium`
  - `Curl_hash_count`
  - `Curl_hash_str`
  - `curlx_str_key_compare`
  - `Curl_hash_start_iterate`
  - `Curl_hash_next_element`
- Internal helpers:
  - `hash_elem_create`
  - `hash_elem_clear_ptr`
  - `hash_elem_destroy`
  - `hash_elem_unlink`
  - `hash_elem_link`

## Control Flow
- `Curl_hash_init()` seeds the hash metadata but deliberately does not allocate the table yet.
- `Curl_hash_add2()`:
  - allocates the slot table lazily on first insertion,
  - scans the target bucket for an existing key,
  - if found, destroys the old payload and overwrites the stored pointer/dtor,
  - otherwise allocates a new element with inline key storage and inserts it at the bucket head.
- `Curl_hash_add()` is the default-dtor wrapper over `Curl_hash_add2()`.
- `Curl_hash_delete()` finds a matching element, unlinks it, destroys payload and node, and returns `0` on success.
- `Curl_hash_pick()` searches the computed bucket and returns the stored payload pointer or `NULL`.
- `Curl_hash_clean()` and `Curl_hash_destroy()` remove all entries; `destroy` additionally frees the slot table and resets slot count.
- `Curl_hash_clean_with_criterium()` removes entries selected by an external predicate.
- Iteration:
  - `Curl_hash_start_iterate()` initializes the iterator
  - `Curl_hash_next_element()` walks current bucket nodes, then advances to the next non-empty bucket
- Debug builds store sentinel values in the hash and iterator to catch misuse.

## Dependencies
- `hash.h`
- allocator helpers `curlx_malloc`, `curlx_calloc`, `curlx_free`, `curlx_safefree`
- common memory/string primitives like `memcpy` and `memcmp`

## Integration Points
- Used as a generic internal container across curl subsystems that need key/value lookup with explicit destruction control.
- The split between table-level destructor and per-element destructor supports both homogeneous and custom-entry ownership models.

## Risks
- Keys are opaque byte sequences with caller-supplied hash/compare functions; incorrect comparator/hash pairing can silently break table behavior.
- Replacement destroys old payloads before storing new ones, so callers must not rely on old pointers after reinsertion.
- Iteration order is bucket-dependent and unstable, which matters for any caller that accidentally assumes determinism.

## Test/Build Signals
- Embedded unit annotations mention tests `1305`, `1602`, and `1603`.
- Debug sentinels provide extra misuse detection in debug builds.
- Strong verification cases include collision handling, replace semantics, custom destructors, criterium cleanup, and iteration over sparse tables.
