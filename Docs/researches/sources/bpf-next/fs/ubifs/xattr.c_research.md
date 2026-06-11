# Research: sources/bpf-next/fs/ubifs/xattr.c

Source group: `group-003679-6c6927028da1`
Grouped report: `Docs/researches/groups/group-003679-6c6927028da1_research.md`

## `sources/bpf-next/fs/ubifs/xattr.c`
- Implements UBIFS extended attributes by storing each xattr value in a dedicated inode and each xattr name in an xentry node, reusing directory/TNC/journal machinery.
- Important functions are `create_xattr()`, `change_xattr()`, `ubifs_xattr_set()`, `ubifs_xattr_get()`, `ubifs_listxattr()`, `remove_xattr()`, `ubifs_purge_xattrs()`, and the VFS-facing `xattr_get` / `xattr_set` handlers.
- Dependencies are explicit: budgeting (`ubifs_budget_space`), inode creation (`ubifs_new_inode`), TNC lookups/iteration, journal update helpers, fscrypt names, and optional LSM hooks under `CONFIG_UBIFS_FS_SECURITY`.
- Integration role: exports `ubifs_xattr_handlers[]`, `ubifs_listxattr()`, `ubifs_purge_xattrs()`, and security-init support used during inode creation and VFS xattr operations.
- Risks visible here: `create_xattr()` clears `UBIFS_CRYPT_FL` unconditionally on its failure rollback path, which can clobber an existing encryption flag unrelated to the failing xattr; `ubifs_listxattr()` sizes by total stored names but filters some names from output, so the reported required length may overestimate visible output.
- Study notes: xattrs are synchronous, capped at `UBIFS_MAX_INO_DATA`, and accounted against both flash budget and `host_ui->{xattr_cnt,xattr_size,xattr_names}`. Locking is split between `xattr_sem` for xattr namespace ops and `ui_mutex` for host inode metadata updates.
