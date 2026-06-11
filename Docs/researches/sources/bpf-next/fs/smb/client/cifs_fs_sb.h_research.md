# Research: sources/bpf-next/fs/smb/client/cifs_fs_sb.h

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/smb/client/cifs_fs_sb.h`
- Purpose: mount-superblock private state and mount flag definitions for CIFS.
- Important symbols/configuration: many `CIFS_MOUNT_*` bit flags define mount semantics such as permission checks, inode numbering, prefix-path handling, dir-handle cache disablement, DFS disablement, and cache assumptions; `struct cifs_sb_info` stores tcon linkage, NLS table, fs context, mount flags, prepath, and root dentry.
- Dependencies: rbtrees, delayed work, RCU, and CIFS-specific link/context types from elsewhere.
- Integration role: shared mount-state carrier used across lookup/path/unicode/caching code. For example, `prepath` and `CIFS_MOUNT_USE_PREFIX_PATH` are consumed by cached-dir path logic; remap flags are consumed by unicode helpers.
- Risks: many behaviors are bitfield-driven and globally affect path translation, security, and caching; comments indicate some flags exist to mirror or override VFS state, so divergence between mount flags and superblock flags is possible.
- Study notes: `root` becomes valid only after mount completes, which matters for code like cached-dir open that rejects a NULL root.
