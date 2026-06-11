# Research: sources/bpf-next/include/linux/fscache.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fscache.h`
Purpose: network-filesystem-facing FS-Cache API with feature-gated inline stubs.
Key symbols/config: compile-time availability macros, `enum fscache_want_state`, `enum fscache_cookie_state`, `struct fscache_volume`, `struct fscache_cookie`, acquire/use/release/update/invalidate helpers, read/write operation wrappers, and cache writeback helpers.
Dependencies/integration: depends on `netfs.h`, `writeback.h`, and backend `netfs_cache_ops`; netfs code uses these wrappers to stay buildable with or without FS-Cache.
Risks/study notes: many wrappers silently return `NULL` or `-ENOBUFS` when unavailable; callers must treat “cache absent” as normal, not fatal. State/flag fields are dense and concurrency-heavy; invalidation and local-write flags are key when studying cache coherency.
