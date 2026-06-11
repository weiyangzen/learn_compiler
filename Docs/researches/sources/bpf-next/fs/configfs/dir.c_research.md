# Research: sources/bpf-next/fs/configfs/dir.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/configfs/dir.c`
Purpose: implements configfs directories, hierarchy attachment/detachment, lookup/readdir, mkdir/rmdir, group registration, and dependency tracking. Important symbols: global `configfs_dirent_lock`, `configfs_subsystem_mutex`, dirent/fragment allocation helpers, attach/detach flows (`configfs_attach_item/group`, `configfs_detach_*`), `configfs_mkdir()`, `configfs_rmdir()`, `configfs_lookup()`, `configfs_readdir()`, and exported registration/dependency APIs. Dependencies are extensive: `config_item`/`config_group` callbacks, VFS inode/dentry locking, symlink coordination, fragments, and module pinning. Integration role: this is the namespace/lifecycle core of configfs; risks/study notes include intricate lock ordering (inode lock then `configfs_dirent_lock`), staged invisibility via `CONFIGFS_USET_CREATING`, rollback paths on partial attach failure, recursive default-group handling, and cross-subsystem dependency accounting via `s_dependent_count`.
