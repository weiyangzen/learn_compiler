# Research: sources/bpf-next/include/linux/mbcache.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mbcache.h`
Declares the metadata block cache interface used by filesystems: `struct mb_cache`, `struct mb_cache_entry`, lifecycle APIs, lookup/iteration helpers, and `mb_cache_entry_put()` inline refcount logic. The entry struct combines global list linkage, hashed linkage under bitlocks, a refcount, immutable key/value, and reusable/reference flags.
Dependencies are hash/list/atomic/fs primitives. Integration role is shared FS infrastructure, likely for extended-attribute or metadata block dedup caches; main risks are concurrency correctness around hashed lifetime (`e_refcnt > 0` guarantee), wakeup timing in the inline `put`, and the split between reusable vs. deletable entries.
