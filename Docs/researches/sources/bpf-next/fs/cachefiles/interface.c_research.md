# Research: sources/bpf-next/fs/cachefiles/interface.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/interface.c`
- **Purpose:** Implements `struct fscache_cache_ops` for CacheFiles: object allocation, lookup, withdraw, invalidation, resize, and write preparation.
- **Important symbols:** `cachefiles_alloc_object()`, ref helpers `cachefiles_{see,grab,put}_object()`, `cachefiles_adjust_size()`, `cachefiles_lookup_cookie()`, `cachefiles_resize_cookie()`, `cachefiles_commit_object()`, `cachefiles_clean_up_object()`, `cachefiles_withdraw_cookie()`, `cachefiles_invalidate_cookie()`, exported ops table `cachefiles_cache_ops`.
- **Dependencies:** FS-Cache cookies/volumes, object slab `cachefiles_object_jar`, key cooking, on-demand init/cleanup, tmpfile and xattr helpers, secure credential override.
- **Integration role:** This is the handshake layer between generic FS-Cache and CacheFiles-specific VFS objects. It creates `cachefiles_object`, resolves backing files, and defines how cookies are invalidated or retired.
- **Risks:** Object lifetime is subtle: `cookie->cache_priv`, `object->file`, tmpfile replacement, and list membership all change under concurrency. Invalidation swaps `object->file` while permitting I/O resumption, so stale references are a key concern.
- **Study notes:** Start with `cachefiles_cache_ops` then inspect each callback. `cachefiles_lookup_cookie()` and `cachefiles_withdraw_cookie()` are the main attach/detach flow.
