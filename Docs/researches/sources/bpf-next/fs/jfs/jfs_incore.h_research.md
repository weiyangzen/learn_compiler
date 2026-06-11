# Research: sources/bpf-next/fs/jfs/jfs_incore.h

Source group: `group-003600-1893ae904872`
Grouped report: `Docs/researches/groups/group-003600-1893ae904872_research.md`

## `sources/bpf-next/fs/jfs/jfs_incore.h`
- Purpose: defines JFS-private in-core inode and superblock state, including inline root/data overlays, locking primitives, commit flags, and helper accessors.
- Important symbols: `struct jfs_inode_info`, `struct jfs_sb_info`, `JFS_IP()`, `JFS_SBI()`, `jfs_dirtable_inline()`, `isReadOnly()`, `IREAD_LOCK/IWRITE_LOCK`, commit flags like `COMMIT_Dirtable`, `COMMIT_Inlineea`, `COMMIT_Synclist`.
- Configuration/layout: the `union u` overlays file xtree root, directory dirtable+dtroot, and symlink/inline-EA storage onto the same inode-private space; directory mode uses `i_dirtable` plus `i_dtroot`.
- Dependencies: pulls in `jfs_xtree.h` and `jfs_dtree.h`; nearly all JFS code uses these fields/macros.
- Integration role: this is the shared state contract tying dtree, xtree, imap, commit, and mount code together.
- Risks: union overlays are size-sensitive and easy to misuse; `isReadOnly()` is a policy shortcut based on presence of a journal pointer; multiple locks (`rdwrlock`, `commit_mutex`, `ag_lock`, `xattr_sem`) require discipline.
- Study notes: map the field aliases (`i_xtroot`, `i_dirtable`, `i_dtroot`, `i_inline_*`) before reading mutation code elsewhere, because many functions operate on the same storage through different views.
