# Research: sources/bpf-next/tools/lib/bpf/hashmap.c

Source group: `group-004426-c2070cc53dfd`
Grouped report: `Docs/researches/groups/group-004426-c2070cc53dfd_research.md`

## `sources/bpf-next/tools/lib/bpf/hashmap.c`
- Purpose: implements a generic, non-thread-safe separate-chaining hashmap used across libbpf utilities.
- Important symbols: `hashmap__init()`, `hashmap__new()`, `hashmap__clear()`, `hashmap__free()`, `hashmap_insert()`, `hashmap_find()`, and `hashmap_delete()`. Internal helpers `hashmap_grow()`, `hashmap_find_entry()`, `hashmap_add_entry()`, and `hashmap_del_entry()` manage bucket chains and resizing.
- Dependencies/configuration: depends on callbacks supplied by callers for hashing and equality, and on `hash_bits()` from the header for bucket selection. It uses `ERR_PTR`/`IS_ERR_OR_NULL` conventions for allocation failures.
- Integration role: basic reusable container for places where libbpf needs dynamic name/value tracking without external dependencies; in this subset, `btf_dump.c` uses it to count duplicate type and identifier names.
- Risks: no synchronization, no shrink path, and duplicate-key behavior depends entirely on insertion strategy. Memory ownership of keys/values is up to the caller; the map frees only entry nodes. Growth is by bucket doubling once load exceeds roughly 75%.
- Study notes: the implementation is intentionally small and policy-light. The most relevant behavior difference is `HASHMAP_APPEND`, which turns the structure into a multimap and makes iteration-by-key more important than `find()`.
