# Research: sources/bpf-next/fs/cachefiles/volume.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/volume.c`
- **Purpose:** Manages per-volume cache directories and fanout directories.
- **Important symbols:** `cachefiles_acquire_volume()`, `cachefiles_free_volume()`, `cachefiles_withdraw_volume()`, internal `__cachefiles_free_volume()`.
- **Dependencies:** FS-Cache volumes, directory helpers, volume xattr helpers, secure credential override.
- **Integration role:** Maps an FS-Cache volume to an on-disk directory `I<key>` plus 256 `@xx` fanout subdirectories, then links it into `cache->volumes`.
- **Risks:** Creation path retries on stale volume xattrs by burying and recreating the directory. Fanout creation is all-or-nothing; partial failures require cleanup of already pinned directories.
- **Study notes:** This file explains the physical namespace shape used later by object lookup in `namei.c`.
