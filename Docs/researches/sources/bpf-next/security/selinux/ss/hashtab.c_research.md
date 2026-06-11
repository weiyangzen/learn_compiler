# Research: sources/bpf-next/security/selinux/ss/hashtab.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/hashtab.c`
Purpose: generic ordered hash-table implementation used by SELinux policy databases.

Important symbols/configuration: `hashtab_compute_size()` rounds element hints up to a power of two; `hashtab_init()`, `__hashtab_insert()`, `hashtab_map()`, `hashtab_destroy()`, and `hashtab_duplicate()` provide the lifecycle; debug builds expose distribution stats; slab cache comes from `hashtab_cache_init()`.

Dependencies/integration: depends on `hashtab.h` plus `security.h` for cache init declaration context; policy symbol tables and boolean tables use this as the backing store.

Risks/study notes: ordering within buckets depends on caller-supplied comparator semantics; duplicate-copy cleanup relies on caller-provided `destroy()` for datum ownership, so misuse can leak or double-free.
