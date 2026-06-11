# Research: sources/bpf-next/fs/jfs/jfs_umount.c

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_umount.c`
- Purpose: unmount-time teardown for JFS, including final journal flushes, map/inode shutdown, metadata writeback, superblock cleanup, and log closure.
- Important symbols/configuration: `jfs_umount()` handles full unmount; `jfs_umount_rw()` is the read-write shutdown helper; both flush the journal before final sync and call `updateSuper(FM_CLEAN)` before `lmLogClose()`.
- Dependencies/integration: complements `jfs_mount.c`; uses `jfs_flush_journal`, `diUnmount/diFreeSpecial`, `dbUnmount/dbSync`, `filemap_write_and_wait`, and log locking to prevent `write_special_inodes()` from seeing partially torn-down `sbi` fields.
- Risks/study notes: ordering is critical: it flushes journal first, nulls special inode pointers under `LOG_LOCK(log)`, writes metadata home, then marks the superblock clean; the comment around `write_special_inodes` highlights a real race being avoided.
