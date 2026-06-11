# Research: sources/bpf-next/fs/9p/cache.h

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/cache.h`
- Purpose: declares FS-Cache helpers or compiles them out when `CONFIG_9P_FSCACHE` is disabled.
- Dependencies/integration: used by inode/session setup paths. Study note: there is no stub for `v9fs_cache_session_get_cookie()` because callers are already under `#ifdef CONFIG_9P_FSCACHE`.
