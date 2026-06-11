# Research: sources/bpf-next/fs/9p/vfs_super.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/vfs_super.c`
- Purpose: fs_context mount path, superblock setup, statfs/drop-inode/writeback policy, and unmount/session teardown for 9P.
- Dependencies/integration: allocates `v9fs_session_info`, initializes the session through `v9fs_session_init()`, builds the root inode from the attached fid, and selects cached vs noncached dentry ops. Risks/study notes: mount-time policy is concentrated here; noncached mounts force inode dropping to keep metadata fresh, while cached mounts retain dentries/inodes.
