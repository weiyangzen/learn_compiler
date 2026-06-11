# Research: sources/bpf-next/fs/jfs/namei.c

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/jfs/namei.c`
Purpose: JFS directory inode operations implementation: create, mkdir, unlink, rmdir, rename, symlink, link, mknod, lookup, NFS filehandle helpers, and OS/2-style case-insensitive dentry behavior.

Important symbols/configuration: `free_ea_wmap()` cleans uncommitted EA extents, `commitZeroLink()` transitions unlinked regular files/symlinks into truncate-from-pmap mode, `jfs_free_zero_link()` later frees working-map resources, `jfs_ci_*` implements case-insensitive hash/compare/revalidate for `JFS_OS2`. Directory ops are published via `jfs_dir_inode_operations` and `jfs_dir_operations`.

Dependencies/integration: directory mutations are done through dtree helpers (`dtSearch/Insert/Delete/Modify/InitRoot/Empty`), file block teardown via xtree (`xtInitRoot`, `xtInsert`, `xtTruncate`, `xtTruncate_pmap`), transaction manager (`txBegin/Commit/Abort/End`, `tblock` flags like `COMMIT_CREATE/DELETE/PMAP`), ACL/security/xattr setup, quotas, and inode commit mutex ordering.

Risks: unlink/rename of zero-link targets is multi-phase and may require repeated synchronous commits to finish `xtTruncate_pmap()`. The case-insensitive revalidate path explicitly does not support rename-to-same-name-different-case on positive dentries. Several operations depend on careful lock ordering between parent/child/victim inodes.

Study notes: the key pattern is “directory dtree update + inode state update + txCommit”. For deletes, separate “remove name now” from “finish storage reclamation over one or more transactions”.
