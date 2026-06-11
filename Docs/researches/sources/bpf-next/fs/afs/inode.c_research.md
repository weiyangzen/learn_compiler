# Research: sources/bpf-next/fs/afs/inode.c

Source group: `group-003524-13ebfbec8547`
Grouped report: `Docs/researches/groups/group-003524-13ebfbec8547_research.md`

## `sources/bpf-next/fs/afs/inode.c`
- **Purpose:** Creates and updates Linux inodes from AFS vnode/status data, manages symlink payload caching, getattr/setattr, root inode construction, and inode eviction.
- **Key symbols:** `afs_inode_init_from_status()`, `afs_apply_status()`, `afs_vnode_commit_status()`, `afs_iget()`, `afs_root_iget()`, `afs_get_link()`, `afs_setattr()`, `afs_evict_inode()`.
- **Dependencies/integration:** Consumes status/callback results produced by `fsclient.c` and `fs_operation.c`, installs the file/dir/symlink ops from `file.c` and `dir.c`, and relies on netfs/fscache for cached content and writeback state.
- **Risks/study notes:** Data-version reconciliation is the critical invariant: expected increments allow local cache edits, unexpected jumps invalidate cached dir/data and may resize the file. Directory `stat.size` is intentionally reported from `remote_i_size`, not the locally edited blob size. Symlink content reuses the same single-buffer path as directories, so the `AFS_VNODE_DIR_READ` flag covers both cases.
