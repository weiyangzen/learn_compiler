# Research: sources/bpf-next/fs/xfs/scrub/orphanage.c

Source group: `group-003696-406b3f8e4490`
Grouped report: `Docs/researches/groups/group-003696-406b3f8e4490_research.md`

## `sources/bpf-next/fs/xfs/scrub/orphanage.c`
- Purpose: manages the online-repair orphanage (`/lost+found`) and implements “adoption” moves that reconnect orphaned files into the directory tree.
- Important symbols: `xrep_orphanage_create`, `xrep_chown_orphanage`, `xrep_orphanage_iolock_two`, `xrep_adoption_trans_alloc`, `xrep_adoption_compute_name`, `xrep_adoption_move`, `xrep_adoption_trans_roll`.
- Dependencies/integration: mixes VFS dentries (`d_find_alias`, `start_creating_noperm`, `vfs_mkdir`) with XFS transaction/quota logic, parent-pointer updates (`xfs_parent_addname`), directory edits (`xfs_dir_createname`, `xfs_dir_replace`), and dirent hooks (`xfs_dir_update_hook`) so live scanners can observe the move.
- Risks/study notes: concurrency and dcache coherence are central; code checks for unexpected positive dentries, invalidates dentries after adoption, and must juggle IOLOCK/ILOCK rules around both child and orphanage. Adoption also reserves quota/space for the orphanage and possibly the child `..` rewrite.
