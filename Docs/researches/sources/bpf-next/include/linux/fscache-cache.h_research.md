# Research: sources/bpf-next/include/linux/fscache-cache.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fscache-cache.h`
Purpose: backend-facing FS-Cache cache-provider interface.
Key symbols/config: `enum fscache_cache_state`, `struct fscache_cache`, `struct fscache_cache_ops`, global workqueue/waitqueue, cache/volume/cookie reference helpers, and stats macros under `CONFIG_FSCACHE_STATS`.
Dependencies/integration: consumed by cache backend implementations; coupled to `fscache.h` front-end cookies and `netfs_cache_resources`.
Risks/study notes: object accounting via `fscache_count_object()` / `uncount_object()` gates cache withdrawal; missing decrements can stall teardown. `fscache_cookie_state()` uses acquire semantics, signaling concurrency sensitivity.
