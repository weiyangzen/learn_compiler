# Research: sources/bpf-next/fs/gfs2/ops_fstype.c

Source group: `group-003589-3acc6f8ede9d`
Grouped report: `Docs/researches/groups/group-003589-3acc6f8ede9d_research.md`

## `sources/bpf-next/fs/gfs2/ops_fstype.c`
- Purpose: Superblock/mount/remount/unmount implementation, mount-option parsing, filesystem context handling, and per-filesystem runtime setup/teardown.
- Important symbols/configuration: `init_sbd`, `free_sbd`; on-disk superblock parsing `gfs2_read_super`, `gfs2_read_sb`, `gfs2_check_sb`; locking/bootstrap `init_names`, `gfs2_lm_mount`, `init_locking`; journal/statfs/quota inode setup `init_journal`, `init_statfs`, `init_inodes`, `init_per_node`; mount entry `gfs2_fill_super`, reconfigure `gfs2_reconfigure`; `gfs2_fs_parameters` mount-option table.
- Dependencies: VFS fs_context APIs, glock/lock-manager hooks, recovery/journal/quota/statfs subsystems, workqueue creation, on-disk structure parsing, and per-node metadata lookups.
- Integration role: This is the top-level coordinator that wires together lock manager, journals, statfs, quota, worker threads, and VFS-visible root dentries. It decides when first-mounter recovery happens and when runtime threads start.
- Risks: The mount path is long and stateful, with many partial-init unwind edges. Locking protocol and journal-id initialization must align with `lock_dlm.c`; wrong ordering can leave mounts hanging on `SDF_NOJOURNALID`. Remount disallows many option changes, which is intentional.
- Study notes: Read `gfs2_fill_super` as the high-level control flow for the whole filesystem. `gfs2_fs_parameters` and `gfs2_parse_param` are the authoritative visible mount configuration in this subset.
