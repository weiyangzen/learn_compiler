# Research: sources/bpf-next/fs/cachefiles/security.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/security.c`
- **Purpose:** Establishes and refines credentials/security context used for kernel-side cache access.
- **Important symbols:** `cachefiles_get_security_ID()`, `cachefiles_determine_cache_security()`, internal `cachefiles_check_cache_dir()`.
- **Dependencies:** kernel creds API, LSM hooks (`set_security_override`, `set_create_files_as`, inode create/mkdir checks).
- **Integration role:** Startup security bootstrap. First creates `cache->cache_cred`, then switches create context to match the cache root directory before VFS object creation begins.
- **Risks:** Security override state must always be restored correctly; error paths deliberately preserve/restore active creds in a specific order.
- **Study notes:** Pair this with `cachefiles_begin_secure()/end_secure()` in `internal.h` and the startup flow in `cache.c`.
