# Research: sources/bpf-next/fs/gfs2/quota.h

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/quota.h`
- Purpose: Public quota API surface and a small inline helper for lock-and-check behavior.
- Important symbols/configuration: quota hold/lock/check/change/sync/refresh/init/cleanup prototypes; `NO_UID_QUOTA_CHANGE` / `NO_GID_QUOTA_CHANGE`; inline `gfs2_quota_lock_check`; exported shrinker/hash init declarations.
- Dependencies: VFS quota types, `gfs2_alloc_parms`, `list_lru`.
- Integration role: Used by allocation and inode-manipulation paths to bracket quota-sensitive operations and by mount/teardown code to initialize quota infrastructure.
- Risks: `gfs2_quota_lock_check` acquires quota state and may leave it held on success by design; callers must pair with `gfs2_quota_unlock`.
- Study notes: This header shows the intended high-level call pattern better than `quota.c`, especially for ordinary allocation paths.
