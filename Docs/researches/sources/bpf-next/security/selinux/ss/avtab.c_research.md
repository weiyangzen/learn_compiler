# Research: sources/bpf-next/security/selinux/ss/avtab.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/avtab.c`
Purpose: core implementation of the SELinux access vector table, the hashed rule store for allow/audit/type-transition and extended-permission entries.

Important symbols/configuration: `avtab_insert()` maintains bucket ordering via `avtab_node_cmp()` and rejects duplicate non-xperm rules; `avtab_read_item()` parses both old and new binary policy formats and validates version-specific features like xperms/conditional xperms; `avtab_alloc()` sizes the hash table from rule count, capped by `MAX_AVTAB_HASH_BUCKETS`; slab caches are initialized by `avtab_cache_init()`.

Dependencies/integration: depends on `policydb`, policy-file I/O helpers, and `avtab.h` types; read/write paths are part of policy binary import/export, while search helpers support runtime services and conditional evaluation.

Risks/study notes: policy-version conditionals are dense and security-critical; duplicate handling differs between normal and conditional tables; xperm entries allocate separate slab objects, so insertion/destruction correctness matters for leak safety.
