# Research: sources/bpf-next/fs/f2fs/dir.c

Source group: `group-003577-10a444fc112f`
Grouped report: `Docs/researches/groups/group-003577-10a444fc112f_research.md`

## `sources/bpf-next/fs/f2fs/dir.c`
- Purpose: directory lookup, insertion, deletion, iteration, and inode/dentry metadata initialization for F2FS directories, covering hashed directory layout, inline directories, encrypted names, and casefolded names.
- Important symbols: `f2fs_setup_filename()`, `__f2fs_find_entry()`, `f2fs_find_target_dentry()`, `f2fs_add_dentry()`, `f2fs_do_add_link()`, `f2fs_delete_entry()`, `f2fs_readdir()`, `f2fs_init_inode_metadata()`, `f2fs_update_parent_metadata()`, plus `f2fs_dir_operations`.
- Configuration switches: `CONFIG_UNICODE` enables casefold setup/matching and optional fallback from hashed lookup to linear scan; `CONFIG_FS_ENCRYPTION` affects filename preparation/matching and encrypted-directory `readdir` name translation.
- Directory layout logic: bucketed hash lookup uses `dir_buckets()`, `bucket_blocks()`, and `dir_block_index()` to map hash/depth to data pages. `f2fs_find_target_dentry()` scans bitmap-backed dentry blocks, while `find_in_level()` and `__f2fs_find_entry()` walk levels and optionally cache the last collision hash/depth on the inode.
- Integration role: sits between VFS directory operations and F2FS data-page storage. It relies on data-folio helpers from `data.c`, inline-directory helpers from elsewhere, fscrypt/casefold helpers, and inode metadata update paths.
- Metadata creation path: `f2fs_init_inode_metadata()` allocates/loads the inode folio, creates `.`/`..` for new directories, initializes ACL/security/encryption context, stores filename metadata in the inode, and coordinates link/orphan bookkeeping.
- Risks: name handling is subtle because on-disk matching may involve plaintext, encrypted names, no-key names, and casefolded comparisons. Hash lookup can fall back to linear mode depending on mount policy, and corrupted directory entries trigger fsck-needed signaling. Deletion also opportunistically truncates empty dentry pages, so page-state and dirty-tag handling matter.
- Study notes: follow one full lifecycle: `f2fs_prepare_lookup()` -> `__f2fs_find_entry()` -> `f2fs_add_dentry()` / `f2fs_delete_entry()` -> `f2fs_readdir()`. The filename-preparation structs are the key abstraction for understanding how encryption and casefolding are unified.
