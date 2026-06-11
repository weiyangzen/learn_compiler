# Research: sources/bpf-next/fs/ubifs/dir.c

Source group: `group-003675-d08147bdaa47`
Grouped report: `Docs/researches/groups/group-003675-d08147bdaa47_research.md`

## `sources/bpf-next/fs/ubifs/dir.c`
Purpose: UBIFS directory/VFS operations: lookup, create, link/unlink, mkdir/rmdir, mknod, symlink, tmpfile, rename/exchange/whiteout, readdir, and directory-specific getattr/open/seek/release behavior.

Important symbols/configuration:
- `ubifs_new_inode()` allocates and initializes new UBIFS inodes, including fscrypt setup, inherited flags, orphan handling, and initial operation tables.
- `inherit_flags()` carries `UBIFS_COMPR_FL`, `UBIFS_SYNC_FL`, and directory-only `UBIFS_DIRSYNC_FL`.
- Lookup path: `ubifs_lookup()` plus `dbg_check_name()`, with fscrypt-aware hashed/name lookup variants.
- Mutation paths budget explicitly via `struct ubifs_budget_req` before journal updates.
- `ubifs_readdir()` implements cookie/hash-based directory iteration using `struct ubifs_dir_data`; offsets are hash-derived, not true linear positions.
- Rename logic is split across `do_rename()` and `ubifs_xrename()`, including `RENAME_WHITEOUT` support via `create_whiteout()`.

Dependencies/integration:
- Integrates with fscrypt filename setup/validation, inode creation, security xattr initialization, orphan handling, budgeting, and journal functions such as `ubifs_jnl_update()`, `ubifs_jnl_rename()`, `ubifs_jnl_xrename()`.
- Uses debug checks from `debug.c`/`debug.h`, especially `dbg_check_synced_i_size()`.
- Inode operation tables reference implementations in `file.c` and elsewhere (`ubifs_setattr`, `ubifs_fsync`, `ubifs_ioctl`, xattr ops).

Risks:
- The code deliberately permits unlink/rmdir to proceed even after `-ENOSPC` budgeting failure, relying on reserved deletion space; this is intentional but subtle.
- New non-xattr inodes start with `nlink = 0` and are orphaned until linked/journaled; crash consistency depends on correct orphan cleanup.
- `readdir()` cookies are hash-based and collision-prone by design; the file comment explicitly says this is not sufficient for NFS-style full seekdir/telldir semantics.
- Rename has many coupled size/nlink rollback paths; errors must restore directory sizes, nlinks, and whiteout state precisely.

Study notes:
- `ui_mutex` locking is the per-inode serialization layer UBIFS uses underneath VFS inode locking.
- Encryption context consistency is checked on lookup for encrypted dirs pointing to subdirs/symlinks.
- Directory size accounting is explicit and based on `CALC_DENT_SIZE(fname_len)` rather than generic VFS helpers.
