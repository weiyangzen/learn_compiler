# Research: sources/bpf-next/fs/f2fs/namei.c

Source group: `group-003580-e384b68b06ae`
Grouped report: `Docs/researches/groups/group-003580-e384b68b06ae_research.md`

## `sources/bpf-next/fs/f2fs/namei.c`

Purpose: implements F2FS directory and pathname operations: inode creation, lookup, link/unlink, symlink, mkdir/rmdir, tmpfile, mknod, rename, whiteout, and extension-based temperature/compression policy at create time.

Important symbols/configuration:
- Extension helpers `is_extension_exist()`, `is_temperature_extension()`, `is_compress_extension()` drive filename-policy matching.
- `f2fs_update_extension_list()` mutates on-disk superblock extension lists, separating cold and hot extensions.
- `set_compress_new_inode()` decides per-new-inode compression behavior using mount options, superblock extension lists, and inherited flags.
- `set_file_temperature()` marks files hot/cold based on extension list membership.
- `f2fs_new_inode()` is the core constructor: allocates nid, initializes ownership/quota/encryption/inline features/flags/extent tree, then applies compression and temperature policies.
- VFS operation implementations include `f2fs_create`, `f2fs_lookup`, `f2fs_unlink`, `f2fs_symlink`, `f2fs_mkdir`, `f2fs_mknod`, `f2fs_tmpfile`, `f2fs_rename`, `f2fs_cross_rename`, `f2fs_rename2`.
- Final exported operation tables: `f2fs_dir_inode_operations`, `f2fs_symlink_inode_operations`, `f2fs_encrypted_symlink_inode_operations`, `f2fs_special_inode_operations`.

Dependencies:
- Broadly depends on F2FS inode/node/segment/xattr/ACL helpers, fscrypt, quota, Unicode casefolding, and tracepoints.
- Uses many internal locking/protocol helpers: `f2fs_lock_op()`, `f2fs_add_link()`, `f2fs_handle_failed_inode()`, orphan handling, project quota inheritance checks.

Integration role:
- This is the filesystem’s VFS-facing namespace layer.
- It connects user-visible path operations to nid allocation, inode instantiation, directory entry manipulation, orphan tracking, and sync semantics.
- Rename/tmpfile flows coordinate with recovery/orphan logic in other F2FS subsystems.

Risks:
- `f2fs_update_extension_list()` uses `memcpy(extlist[i], extlist[i + 1], F2FS_EXTENSION_LEN * (total_count - i - 1));`; the source/destination ranges overlap, so `memmove` would normally be safer. In-kernel `memcpy` on overlap is undefined by interface.
- Extension policy is split between superblock lists and mount-option lists; behavior depends on both and on lock coverage (`sb_lock` only around superblock list reads).
- Rename logic is intricate: project quota restrictions, inline-dir conversion, whiteout handling, orphan lifecycle, and `i_pino` maintenance all need to stay consistent for fsck/recovery.
- `f2fs_lookup()` deliberately avoids negative dentry caching for casefolded Unicode cases; behavior differs by config and VFS expectations.

Study notes:
- Start with `f2fs_new_inode()` to understand feature inheritance order: quota/project id, encryption, extra attrs, inline xattrs/dentry/data, compression, temperature.
- Then follow one simple path (`f2fs_create`) and one hard path (`f2fs_rename`) to see how namei delegates to lower-level metadata operations.
