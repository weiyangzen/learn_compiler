# Research: sources/bpf-next/fs/cachefiles/namei.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/namei.c`
- **Purpose:** Backing filesystem namespace management: directory creation/pinning, file lookup/open/create, tmpfile commit, object deletion/burial, and daemon cull/in-use operations.
- **Important symbols:** inode-in-use markers `cachefiles_{mark,unmark}_inode_in_use()`, `cachefiles_get_directory()/put_directory()`, `cachefiles_bury_object()`, `cachefiles_delete_object()`, `cachefiles_create_tmpfile()`, `cachefiles_look_up_object()`, `cachefiles_commit_tmpfile()`, `cachefiles_cull()`, `cachefiles_check_in_use()`.
- **Dependencies:** VFS lookup/create/unlink/rename/tmpfile/link, security hooks, `S_KERNEL_FILE` as in-use marker, object/volume naming from other files.
- **Integration role:** Realizes the on-disk layout under `cache/volume/fanout/file`, protects active inodes from culling, and moves stale directories into a graveyard for deferred userspace cleanup.
- **Risks:** This file carries many namespace race paths: start/end create/remove/rename helpers, double-reference expectations, graveyard rename retry loop, and correct marking/unmarking of `S_KERNEL_FILE`.
- **Study notes:** Follow lifecycle transitions: lookup existing object, create tmpfile if absent/stale, commit tmpfile on success, bury or unlink on retirement/invalidation/culling.
