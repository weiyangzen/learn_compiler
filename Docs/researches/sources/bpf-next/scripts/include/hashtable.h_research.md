# Research: sources/bpf-next/scripts/include/hashtable.h

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/include/hashtable.h`
Purpose: small generic hash-table wrapper over `struct hlist_head[]` buckets for host tools. Key symbols are `HASHTABLE_DECLARE/DEFINE`, `hash_head()`, `hash_init()`, `hash_add()`, `hash_del()`, and the `hash_for_each*` iteration macros. It depends on `array_size.h` for compile-time bucket count and on `list.h` for hlist primitives. Integration role: Kconfig uses this style in `internal.h`/`expr.c` for interned expression storage. Risks/study notes: bucket selection is plain modulo on caller-supplied keys, tables must be real arrays (not pointers), and safety/collision behavior is entirely delegated to caller hashing and hlist discipline.
