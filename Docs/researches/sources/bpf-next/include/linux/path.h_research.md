# Research: sources/bpf-next/include/linux/path.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/path.h`
Purpose: small VFS path wrapper API. Important symbols are `struct path`, `path_get()`, `path_put()`, `path_equal()`, and cleanup helper `__free_path_put`. Dependencies are only forward declarations of `dentry` and `vfsmount`; integration role is ubiquitous VFS reference-passing with support for `__free(path_put)` patterns. Risks/study notes: empty paths are allowed for cleanup, but normal lifetime rules still depend on correct refcounting via `path_get/put`.
