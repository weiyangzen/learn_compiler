# Research: sources/binutils-gdb/libctf/ctf-hash.c

Source group: `group-000514-6adc5d1e3845`
Grouped report: `Docs/researches/groups/group-000514-6adc5d1e3845_research.md`

## `sources/binutils-gdb/libctf/ctf-hash.c`
- Purpose: implements libctf’s dynamic hash map/set layer on top of GCC/binutils `hashtab`, used heavily during type insertion, lookup, deduplication, and linking.
- Important symbols:
  - `ctf_helem_t`: internal key/value cell, optionally carries `owner` so per-hash free hooks can be reached.
  - `struct ctf_dynhash`: wraps `struct htab *` plus optional `key_free`/`value_free`.
  - Hash/equality families: `ctf_hash_integer`, `ctf_hash_string`, `ctf_hash_type_key`, `ctf_hash_type_id_key` and matching `*_eq_*`.
  - Core API: `ctf_dynhash_create[_sized]`, `insert`, `remove`, `lookup`, `lookup_kv`, `iter`, `iter_find`, `iter_remove`, `next`, `next_sorted`, `next_remove`, `destroy`.
  - Set API: `ctf_dynset_create`, `insert`, `remove`, `lookup`, `exists`, `lookup_any`, `next`, `destroy`.
- Dependencies: `ctf-impl.h` for types/callbacks/errors, `hashtab.h` for backing table, `libiberty.h` for `xcalloc`/`xstr*`, libc `strcmp`/`malloc`/`free`.
- Integration role:
  - This is foundational infrastructure for `ctf_dict_t` members declared in `ctf-impl.h` such as `ctf_structs`, `ctf_names`, `ctf_link_inputs`, dedup state hashes, symbol caches, and conflict sets.
  - `ctf_dynhash_insert_type` and `ctf_dynhash_lookup_type` specifically bridge string-table names and `ctf_id_t` values for type-name tables.
  - Iterator support is standardized through `ctf_next_t`, so other subsystems reuse one iterator model.
- Risks / edge cases:
  - Memory layout is intentionally variable-size: when no free hooks exist, allocation omits trailing fields via `offsetof`; callers must not assume `owner`, `key_free`, or `value_free` physically exist.
  - `ctf_dynhash_lookup` returns `NULL` for missing keys, so `NULL` values are ambiguous.
  - `ctf_dynhash_next_remove` checks `i->ctn_iter_fun` before null-checking `i`; callers must not pass an uninitialized iterator pointer.
  - Dynset reserves/scrubs `HTAB_EMPTY_ENTRY` and `HTAB_DELETED_ENTRY` using replacement sentinel values, which matters if coerced integer keys can equal those sentinels.
- Study notes:
  - Sorted iteration is eager: `ctf_dynhash_next_sorted` snapshots all pairs into `ctf_next_hkv_t[]`, then sorts with `ctf_qsort_r`.
  - Error convention differs for `_next` APIs: success `0`, errors are positive `ECTF_*`/`errno` values, not negative.
